# Readiness queries (all read-only)

Every query is a SELECT against IBM i SQL services. Verify column names against the shop's release and Technology Refresh before running. Replace `<APPLIB>`, `<APP_OWNER>` and `<AGENT_PROFILES>` with the values gathered in scoping.

## 0. Scoping: who owns the application's data

```sql
-- The profile that owns most of the library's files is the application owner.
-- The library object itself is often owned by a person; don't use that.
SELECT owner, COUNT(DISTINCT system_object_name) AS files
  FROM qsys2.object_privileges
 WHERE system_object_schema = '<APPLIB>'
   AND object_type = '*FILE'
 GROUP BY owner
 ORDER BY files DESC;
```

If more than one owner comes back, ask the user which is the application owner, and report files owned by the others in the baseline.

## 1. Baseline scan

```sql
-- Security system values
-- Read both value columns: on some releases a numeric value such as QSECURITY
-- comes back blank in CURRENT_NUMERIC_VALUE and is in CURRENT_CHARACTER_VALUE.
SELECT system_value_name, current_numeric_value, current_character_value
  FROM qsys2.system_value_info
 WHERE system_value_name IN ('QSECURITY','QPWDLVL','QALWOBJRST','QAUDCTL','QAUDLVL','QSSLPCL','QCRTAUT');

-- Files any user can reach (*PUBLIC not *EXCLUDE) or with the wrong owner
-- One row per authority entry; DISTINCT keeps each file to one row per finding
SELECT DISTINCT system_object_schema, system_object_name, object_type, authorization_name, object_authority, owner
  FROM qsys2.object_privileges
 WHERE system_object_schema = '<APPLIB>'
   AND object_type = '*FILE'
   AND ((authorization_name = '*PUBLIC' AND object_authority <> '*EXCLUDE')
        OR owner <> '<APP_OWNER>');
-- OBJECT_AUTHORITY = '*AUTL' means public authority comes from an authorization list:
-- check that list's *PUBLIC entry before calling the file open or closed.

-- User profiles that *PUBLIC can use (privilege escalation)
SELECT system_object_name, object_authority
  FROM qsys2.object_privileges
 WHERE object_type = '*USRPRF'
   AND authorization_name = '*PUBLIC'
   AND object_authority <> '*EXCLUDE';

-- Job descriptions that run as a named user
-- The column is AUTHORIZATION_NAME (there is no USER_PROFILE column; SQL0206).
-- It is null for a job description with no user, so test for that too.
SELECT job_description_library, job_description, authorization_name
  FROM qsys2.job_description_info
 WHERE authorization_name IS NOT NULL
   AND authorization_name <> '*RQD';

-- IFS shares (flag any share of / or a broad path)
SELECT server_share_name, path_name, permissions
  FROM qsys2.server_share_info;

-- Function usage that limits database servers: the default for everyone...
SELECT function_id, default_usage, allobj_indicator
  FROM qsys2.function_info
 WHERE function_id IN ('QIBM_DB_ZDA', 'QIBM_DB_DDMDRDA', 'QIBM_DB_SQLADM', 'QIBM_DB_SYSMON');

-- ...and the profiles given their own setting (exceptions only)
SELECT function_id, user_name, usage
  FROM qsys2.function_usage
 WHERE function_id IN ('QIBM_DB_ZDA', 'QIBM_DB_DDMDRDA', 'QIBM_DB_SQLADM', 'QIBM_DB_SYSMON');
```

Read the two together: an empty exceptions list with a default of ALLOWED means every profile can use that server.

Also ask the administrator to run the default-password analysis in report-only mode, and to confirm telnet, ODBC and DDM encryption, the DDM authentication method, and which servers autostart. Map each finding to a gate: exposure and doors to Gate 1, profiles and escalation to Gate 2, audit settings to Gate 4.

## 2. Gate 1: no data leaves its boundary

```sql
-- Inbound: registered exit programs
SELECT exit_point_name, exit_program_library, exit_program
  FROM qsys2.exit_program_info
 ORDER BY exit_point_name;

-- Everything listening
SELECT local_address, local_port, remote_address, tcp_state
  FROM qsys2.netstat_info
 WHERE tcp_state = 'LISTEN'
 ORDER BY local_port;

-- Which job and user hold each listening port (fills the door list's owner column)
SELECT DISTINCT j.local_port, j.job_name, j.authorization_name
  FROM qsys2.netstat_job_info j
 WHERE j.local_port IN (SELECT local_port FROM qsys2.netstat_info WHERE tcp_state = 'LISTEN')
 ORDER BY j.local_port;

-- Outbound connections made by agent profiles, from the audit journal (last 7 days)
-- entry_type_detail 'C' = a connection the system opened outward
SELECT entry_timestamp, qualified_job_name, user_name, remote_address, remote_port
  FROM TABLE(systools.audit_journal_sk(starting_timestamp => CURRENT TIMESTAMP - 7 DAYS))
 WHERE user_name IN (<AGENT_PROFILES>)
   AND entry_type_detail = 'C'
 ORDER BY entry_timestamp DESC;
```

- SK entries exist only when socket auditing (*NETSCK) is on, in QAUDLVL or QAUDLVL2 or in the agent profile's action auditing. Check that first. If it is off, an empty result means "not audited," not "no outbound connections": mark the outbound check `QUESTION`, never `PASS`.

- FAIL if no exit program covers the database host server exit points (QIBM_QZDA_*) or the FTP exit points (QIBM_QTMF_*). Raise DDM/DRDA and remote SQL coverage as a question.
- Match every listening port to a known service (database host server, SSH, HTTP servers, FTP, any MCP or agent endpoint). SSH is a door like any other: record who may use it and how it is logged.
- If Mapepire is listening (default port 8076), ask the administrator for `/QOpenSys/etc/mapepire/iprules.conf`. It filters connections by user and IP address, and the last matching rule wins. No file, or a rule that lets every user connect from every address, is a FAIL. Record which agent profiles may connect and from where.
- A model server running on IBM i (for example llama.cpp's server in PASE, often on port 8080) is a door. Record who may call it, whether it requires a key and which interface it listens on. If it can reach an MCP server for this system, treat the model as an agent on the box: it needs its own profile and an owner, and it goes through every gate like any agent.
- Ask what calls out: SQL HTTP functions, queues, webhooks, FTP pushes, model endpoints. Every outbound path needs an owner and an approval. Customer data sent to a cloud model is an outbound path and needs a written rule.
- Check whether the AI SQL Toolkit for IBM i is installed (it builds into the `DBSDK_V1` library):

```sql
-- Look the library up through OBJECT_PRIVILEGES, not OBJECT_STATISTICS('QSYS', '*LIB'):
-- on some systems that listing returns only one library, so a missing row would
-- look like "not installed" when the library is there.
SELECT DISTINCT system_object_name
  FROM qsys2.object_privileges
 WHERE system_object_schema = 'QSYS'
   AND object_type = '*LIB'
   AND system_object_name = 'DBSDK_V1';
```

  If it is, ask which of its functions are in use. Each one that reaches a model endpoint, a queue, a chat or messaging service, or PASE is an outbound path with an owner and an approval. Mark its support status `QUESTION` unless the shop has confirmed it for production.

## 3. Gate 2: named accountability

```sql
-- Enabled profiles with *ALLOBJ
SELECT authorization_name, status, special_authorities, group_profile_name
  FROM qsys2.user_info
 WHERE special_authorities LIKE '%*ALLOBJ%'
   AND status = '*ENABLED'
 ORDER BY authorization_name;

-- Agent profiles against the baseline
SELECT authorization_name, status, special_authorities, group_profile_name, limit_capabilities,
       initial_program_name, initial_menu_name, attention_key_handling_program_name,
       no_password_indicator, password_expiration_interval,
       object_auditing_value, user_action_audit_level
  FROM qsys2.user_info
 WHERE authorization_name IN (<AGENT_PROFILES>);

-- Programs that adopt owner authority
SELECT program_library, program_name, program_owner, user_profile
  FROM qsys2.program_info
 WHERE user_profile = '*OWNER'
   AND program_library = '<APPLIB>';
```

*ALLOBJ can also come from a group profile: for each agent profile with a group, check the group's special authorities too.

Expected for an agent profile: no special authorities, no group profile, limited capabilities *YES, no initial program, initial menu *SIGNOFF, no attention program, *PUBLIC *EXCLUDE on the profile, object auditing *CHANGE, and action auditing that includes *CMD, *NETSECURE, *NETSCK, *NETUDP, *AUTFAIL, *OBJMGT, *CREATE and *DELETE. One profile per agent; a profile shared by several agents or services is a FAIL. A non-expiring password stored in a config file is a FAIL.

## 4. Gate 3: rollback before autonomy

```sql
-- Unjournaled physical data files (source files excluded)
SELECT o.objname, o.objattribute, o.journaled, o.journal_library, o.journal_name
  FROM TABLE(qsys2.object_statistics('<APPLIB>', '*FILE')) o
  JOIN qsys2.systables t
    ON t.system_table_schema = '<APPLIB>'
   AND t.system_table_name = o.objname
 WHERE o.objattribute = 'PF'
   AND t.file_type = 'D'
   AND o.journaled = 'NO';
```

Any unjournaled physical file an agent could change is a FAIL for that application. Business decisions are undone by a new compensating entry, never by deletion; confirm how the shop reverses one.

## 5. Gate 4: decisions trace to a human

```sql
SELECT system_value_name, current_character_value
  FROM qsys2.system_value_info
 WHERE system_value_name IN ('QAUDCTL', 'QAUDLVL', 'QAUDLVL2');
```

FAIL if auditing is off. Ask who reviews the audit journal and how often. Where agents call other agents, a chain that ends at an agent rather than a person is a FAIL.
