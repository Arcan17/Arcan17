<picture><source media="(max-width: 1011px)" srcset="assets/banner-small.webp"><img src="assets/banner.webp" width="846" alt="Bastian Altamirano. Software Engineer, Applied AI and Automation. AI agents, MCP, Python and TypeScript. Behind the name, real screens of Recadora and ARCAN Hub with fictional data."></picture>

### Building software, automating workflows, integrating AI.

I take products from the first idea to a tested release: interface, API, database, integrations and deployment. Based in Viña del Mar, Chile.

**[Contact me on LinkedIn](https://www.linkedin.com/in/bastian-altamirano/)** &nbsp;·&nbsp; [All repositories](https://github.com/Arcan17?tab=repositories)

## Products

<a href="https://github.com/Arcan17/Arcan17/blob/main/work/recadora.md"><picture><source media="(max-width: 1011px)" srcset="assets/recadora-small.webp"><img src="assets/recadora.webp" width="846" alt="Recadora: a shop chat showing an order summary with a Confirm button. Fictional shop. Next to it, the owner panel on desktop and phone."></picture></a>

**[See how Recadora works](https://github.com/Arcan17/Arcan17/blob/main/work/recadora.md)**. Private code. No customers yet; WhatsApp, Instagram and Shopify are simulated.

<a href="https://arcan17.github.io/contraprueba-showcase/"><picture><source media="(max-width: 1011px)" srcset="assets/contraprueba-small.webp"><img src="assets/contraprueba.webp" width="846" alt="Contraprueba: a purchase order whose reply was lost, followed step by step until another account finds it in the ERP. Fictitious data."></picture></a>

**[Watch Contraprueba and try it](https://arcan17.github.io/contraprueba-showcase/)**. Private code. A laboratory with fictitious data, not used by any company.

<a href="https://github.com/Arcan17/Arcan17/blob/main/work/arcan-hub.md"><img src="assets/arcan-hub.webp" width="415" alt="ARCAN Hub: application pipeline and the week ahead. Synthetic data."></a>
<a href="https://github.com/Arcan17/evalgate"><img src="assets/evalgate.webp" width="415" alt="EvalGate: terminal output of a failed gate after an agent issued a refund without approval."></a>
<a href="https://github.com/Arcan17/ai-company-os-showcase"><img src="assets/ai-company-os.webp" width="415" alt="AI Company OS: a quote waiting for the owner to approve or reject it. Fictional company."></a>
<a href="https://github.com/Arcan17/integrationops"><img src="assets/integrationops.webp" width="415" alt="IntegrationOps: job list with one success and one failure after retries."></a>

## How I design systems you can rely on

<picture><source media="(max-width: 1011px)" srcset="assets/system-small.webp"><img src="assets/system.webp" width="846" alt="How a request moves through my systems: integrate, process, validate, authorize, approve, run. Rejected work goes back, low-risk work can skip the approval, and every step is written to an audit log."></picture>

| Step | Where you can see it |
| --- | --- |
| **Integrate and process** | [IntegrationOps](https://github.com/Arcan17/integrationops): file imports, background jobs, signed webhooks |
| **Validate** | [EvalGate](https://github.com/Arcan17/evalgate): deterministic checks that stop a worse agent in CI |
| **Authorize and audit** | [ARCAN Hub](https://github.com/Arcan17/Arcan17/blob/main/work/arcan-hub.md): credentials per agent and a history of changes |
| **Approve** | [AI Company OS](https://github.com/Arcan17/ai-company-os-showcase), [AgentForge](https://github.com/Arcan17/agentforge), [AgentDesk AI](https://github.com/Arcan17/agentdesk-ai): a person decides |
| **Run once** | [Recadora](https://github.com/Arcan17/Arcan17/blob/main/work/recadora.md): a repeated message is recorded one time. [Contraprueba](https://github.com/Arcan17/contraprueba-showcase): a purchase is never sent again before checking the ERP |

## State and evidence

- **[Recadora](https://github.com/Arcan17/Arcan17/blob/main/work/recadora.md)**, release candidate. Installs from a container and passes a 60-step shop test. The final AI evaluation is still pending.
- **[ARCAN Hub](https://github.com/Arcan17/Arcan17/blob/main/work/arcan-hub.md)**, in private use. Runs on my own server, for my own job search.
- **[Contraprueba](https://github.com/Arcan17/contraprueba-showcase)**, laboratory version 1.0. 45 of 45 test orders correct against real ERPNext and Flowable, 39 with a provoked failure. Nobody outside the project has used it yet.
- **[EvalGate](https://github.com/Arcan17/evalgate)**, open source. 171 tests, public CI, two-minute quickstart.
- **[AI Company OS](https://github.com/Arcan17/ai-company-os-showcase)**, local prototype. 926 tests and a [case study](https://arcan17.github.io/ai-company-os-showcase/).
- **[IntegrationOps](https://github.com/Arcan17/integrationops)**, open source. 100+ tests, runs with Docker Compose.

[DocuSeguro](https://docuseguro.cl), document search with privacy filters. The site is online; the application is paused while I rebuild it.

## How I work with AI

I build with coding agents, mainly Claude Code. They write most of the code. I am responsible for what gets built and whether it is good enough.

- **I decide:** the problem, the requirements, the design, and the limits and permissions.
- **I direct:** I split the work into stages, give the agents context and correct their course.
- **I verify:** I accept or reject each stage with tests, real runs and, on larger projects, a second agent as reviewer.

Most commits in EvalGate, AI Company OS, AgentForge and AgentDesk AI name the assistant as co-author.

## What I work with

- **Products and APIs:** Python, FastAPI, TypeScript, Next.js, React, PostgreSQL, SQLAlchemy
- **Agents and LLMs:** MCP, LangGraph, RAG, tool calling, human approval, evaluation
- **Automation and integrations:** Celery, Redis, signed webhooks, data pipelines, Telegram
- **Quality and operations:** pytest, Playwright, GitHub Actions, Docker, Linux, access control, audit logs

## Open source: AI Connect by TensorPass

- Reported [a false pass in `mcp-check`](https://github.com/tensorpass/aiconnect/issues/1523): an empty result from a typed Python tool was read as a success. Open.
- Reviewed [a fix for the same checker](https://github.com/tensorpass/aiconnect/pull/1414#issuecomment-8084466179) at the author's request, running the full test suite on the branch and on its merge with main.

No pull request of mine has been merged there yet.

## Work with me

I am looking for **remote software engineering roles** in applied AI, automation or integrations, and I take on **freelance projects**. Hybrid also works around Viña del Mar and Valparaíso, Chile.

**[Write to me on LinkedIn](https://www.linkedin.com/in/bastian-altamirano/)**
