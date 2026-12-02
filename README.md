# Pegasus4i plugins for Claude

Plugins from [Pegasus4i](https://pegasus4i.ai) for IBM i shops putting AI agents to work.

## pegasus4i-readiness

A read-only agent-readiness check for IBM i. It walks you through a security baseline, the four governance gates and a portability snapshot, with the SQL to run against IBM i services, before any AI agent gets near your system of record. It never changes your system.

[Read more about the plugin](plugins/pegasus4i-readiness/README.md)

### Install in Claude Code

```
claude plugin marketplace add pegasus4i/claude-plugins
claude plugin install pegasus4i-readiness@pegasus4i
```

Or, inside a session: `/plugin marketplace add pegasus4i/claude-plugins`, then `/plugin install pegasus4i-readiness@pegasus4i`.

### What leaves your machine

Nothing goes to Pegasus4i. The plugin makes no network calls of its own. The queries run on your IBM i, and the results you share stay in your Claude conversation. Leave out customer data and passwords.

## License

Free to use, copy and share unmodified. See [LICENSE](LICENSE).

Pegasus4i is an IBM Business Partner. IBM i and Db2 for i are trademarks of IBM.
