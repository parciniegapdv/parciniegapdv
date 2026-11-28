<p align="right"><a href="README.es.md">Leer en español</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/route-dark.svg">
  <img src="assets/route-light.svg" width="100%" alt="My career as a metro line: TRD Digital (2013), Tech Lead (2017), PapagayoDev (2019), Thoughtworks (2021), Shippify (2022), Airpals (2022 to today), next stop. Four lines: e-commerce, backend and architecture, logistics, applied AI.">
</picture>

# Pablo Arciniega

**Software Architect and backend Tech Lead.** Node.js and TypeScript on AWS and GCP. Remote from Ecuador (UTC-5).

### I design backend platforms a small team can run, and I put AI into production.

For 13+ years I've built logistics, e-commerce, insurance and financial-services systems from scratch. I designed a same-day courier platform that a backend team of two runs end to end and took it through SOC 2 certification. I've led teams of up to 8 engineers, and I shipped an AI agent for a health insurer that books medical appointments, handling 80% of them with no human intervention.

Most of my professional code lives in private client repositories, so this page shows how I work and what I've built.

**CV (PDF):** [English](assets/cv/Pablo-Arciniega-CV-EN.pdf) | [Español](assets/cv/Pablo-Arciniega-CV-ES.pdf)<br>
**Website:** [parciniegapdv.github.io](https://parciniegapdv.github.io)<br>
**LinkedIn:** [linkedin.com/in/parciniega](https://www.linkedin.com/in/parciniega)

## How I work

- **I size the architecture to the team.** At Airpals I chose an event-driven serverless design on GCP (Cloud Run, Cloud Functions, Pub/Sub, Firestore) so a backend team of two could run the whole platform.
- **I write decisions down.** DDD to model the business, and ADRs so every important decision has a written reason.
- **I assume third parties will fail.** Verified webhooks, retries and Pub/Sub queues around Stripe, Twilio and the carriers' tracking APIs absorb their outages.
- **Spec first, then agents.** I brought spec-driven development to Airpals with GitHub Spec Kit, Claude Code and MCP: requirements and a plan before code. Feature delivery time dropped by ~50% while we kept weekly production releases.
- **Compliance is engineering work.** I coordinated Airpals' SOC 2 audit through to certification, writing the infrastructure security policies and documenting the development process.

## Selected work

| Result | What I built | Stack |
| --- | --- | --- |
| **6 months** to MVP | A same-day, multi-carrier courier platform designed from scratch at Airpals, operating in 3 U.S. states with 3 delivery providers. It now serves thousands of users from major enterprise clients. | Node.js, TypeScript, GraphQL, GCP, Stripe, Twilio |
| **80%** of appointments with no human | An AI agent for a health insurer that books appointments through the client's core system and answers questions via RAG. A cache layer for recurring data saves it from waiting on a slow legacy core at every step. | n8n, Gemini, Claude, RAG, vector database |
| **~50%** less delivery time | Spec-driven, AI-assisted development at Airpals, plus an MCP server that lets AI agents quote deliveries directly on the platform. | GitHub Spec Kit, Claude Code, MCP, TypeScript |
| **13 brands**, 450+ locations | E-commerce platform and mobile app for a multi-brand restaurant group in Ecuador, integrated with ERP, POS and payment gateways and scaled from one brand to all 13. I led a team of 5. | Node.js, AWS |

## Route

<details>
<summary>Five stops, from 2013 to today</summary>
<br>

| Years | Company | Role and focus |
| --- | --- | --- |
| 2022 – today | Airpals Courier | Software Architect. Platform design, backend team of 2, SOC 2, MCP server. I report to the CTO. |
| 2022 | Shippify | Software Architect. Led two teams of 4 engineers; rebuilt route suggestion for order dispatch on Elasticsearch. |
| 2021 – 2022 | Thoughtworks | Consultant on the platform team behind a Fortune 500 client's Kafka backbone on AWS, at 99.99% uptime. Terraform and IAM. |
| 2019 – today | PapagayoDev | Founder of my software consultancy, run day to day by its team of 7; I contribute architecture on select projects. |
| 2013 – 2021 | TRD Digital | Backend developer, then Tech Lead from 2017. E-commerce for a 13-brand restaurant group. |

</details>

## Stack

TypeScript and Node.js (NestJS, Express), GraphQL and REST / OpenAPI; serverless and event-driven on AWS and GCP; Kafka and Pub/Sub; PostgreSQL, MySQL, MongoDB, Redis and Elasticsearch; Terraform, Docker, GitHub Actions and GitLab CI; RAG, MCP and n8n.

## Next stop

I'm open to remote **Tech Lead** and **Software Architect** roles, full-time or as a contractor. Ecuador is on UTC-5 all year, so my working day overlaps with U.S. business hours.

**Email:** parciniega67@gmail.com
