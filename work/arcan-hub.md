# ARCAN Hub

One place where AI agents and I keep the same job applications up to date. *In private use. The source code is private.*

![Today: the application pipeline and the week ahead](arcan-today.webp)

**The problem.** I wanted one record of applications, replies and next steps that several AI assistants and I could all update.

**The decision.** One database, one set of rules. Agents connect through MCP or a REST API with their own credentials. Nobody overwrites a record that changed since they read it, and the history keeps who changed what.

| An agent can | An agent cannot |
| --- | --- |
| Read and update the records in its scope | Send applications |
| Add documents and next steps | Delete history |
| See that a record changed and retry | Resolve a disagreement on its own |

![Agents: access, permissions and recent changes](arcan-agents.webp)

**Running today:** a private instance on my own server, with daily backups that have been restored and compared.

**Stack:** TypeScript, Node.js, Hono, React, PostgreSQL, Model Context Protocol, Playwright.

© 2026 Bastian Altamirano. All rights reserved. The screens show synthetic data. [Back to profile](https://github.com/Arcan17)
