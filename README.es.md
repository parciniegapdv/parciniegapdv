<p align="right"><a href="README.md">Read in English</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/route-dark.svg">
  <img src="assets/route-light.svg" width="100%" alt="Mi carrera como una línea de metro: TRD Digital (2013), Tech Lead (2017), PapagayoDev (2019), Thoughtworks (2021), Shippify (2022), Airpals (2022 a hoy), próxima parada. Cuatro líneas: e-commerce, backend y arquitectura, logística, IA aplicada.">
</picture>

# Pablo Arciniega

**Arquitecto de Software y Tech Lead backend.** Node.js y TypeScript sobre AWS y GCP. Remoto desde Ecuador (UTC-5).

### Diseño plataformas backend que un equipo pequeño puede operar, y llevo la IA a producción.

En más de 13 años he construido desde cero sistemas de logística, e-commerce, seguros y servicios financieros. Diseñé una plataforma de courier same-day que opera de punta a punta un equipo backend de dos personas, y la llevé hasta la certificación SOC 2. He liderado equipos de hasta 8 ingenieros y llevé a producción un agente de IA para una aseguradora de salud que agenda citas médicas y resuelve el 80% sin intervención humana.

La mayor parte de mi código profesional vive en repositorios privados de clientes, así que esta página muestra cómo trabajo y lo que he construido.

**CV (PDF):** [Español](assets/cv/Pablo-Arciniega-CV-ES.pdf) | [English](assets/cv/Pablo-Arciniega-CV-EN.pdf)<br>
**Web:** [parciniegapdv.github.io](https://parciniegapdv.github.io)<br>
**LinkedIn:** [linkedin.com/in/parciniega](https://www.linkedin.com/in/parciniega)

## Cómo trabajo

- **Dimensiono la arquitectura para el equipo.** En Airpals elegí un diseño serverless orientado a eventos en GCP (Cloud Run, Cloud Functions, Pub/Sub, Firestore) para que un equipo backend de dos personas pudiera operar toda la plataforma.
- **Dejo las decisiones por escrito.** DDD para modelar el negocio y ADRs para que cada decisión importante tenga su razón documentada.
- **Asumo que los terceros van a fallar.** Webhooks verificados, reintentos y colas en Pub/Sub alrededor de Stripe, Twilio y las APIs de seguimiento de los transportistas absorben sus caídas.
- **Primero la especificación, después los agentes.** Introduje en Airpals el desarrollo guiado por especificaciones con GitHub Spec Kit, Claude Code y MCP: requisitos y plan antes del código. El tiempo de entrega de funcionalidades bajó ~50% y mantuvimos despliegues semanales a producción.
- **El cumplimiento también es ingeniería.** Coordiné la auditoría SOC 2 de Airpals hasta obtener la certificación: redacté las políticas de seguridad de la infraestructura y documenté el proceso de desarrollo.

## Lo que construí

| Resultado | Qué construí | Stack |
| --- | --- | --- |
| **6 meses** hasta el MVP | Una plataforma de courier same-day y multi-carrier diseñada desde cero en Airpals, con operaciones en 3 estados de EE. UU. y 3 proveedores de entrega. Hoy la usan miles de usuarios de grandes clientes enterprise. | Node.js, TypeScript, GraphQL, GCP, Stripe, Twilio |
| **80%** de las citas sin intervención humana | Un agente de IA para una aseguradora de salud que agenda citas a través del sistema core del cliente y responde consultas con RAG. Una capa de caché para la información recurrente evita esperar al core legado en cada paso. | n8n, Gemini, Claude, RAG, base de datos vectorial |
| **~50%** menos tiempo de entrega | Desarrollo guiado por especificaciones y asistido por IA en Airpals, más un servidor MCP que permite a agentes de IA cotizar envíos directamente en la plataforma. | GitHub Spec Kit, Claude Code, MCP, TypeScript |
| **13 marcas**, más de 450 locales | Plataforma de e-commerce y app móvil para un grupo multimarca de restaurantes en Ecuador, integradas con ERP, POS y pasarelas de pago, escaladas de una marca a las 13. Lideré un equipo de 5. | Node.js, AWS |

## Recorrido

<details>
<summary>Cinco paradas, de 2013 a hoy</summary>
<br>

| Años | Empresa | Rol y enfoque |
| --- | --- | --- |
| 2022 – hoy | Airpals Courier | Arquitecto de Software. Diseño de la plataforma, equipo backend de 2, SOC 2, servidor MCP. Reporto al CTO. |
| 2022 | Shippify | Arquitecto de Software. Lideré dos equipos de 4 ingenieros; reconstruí sobre Elasticsearch la sugerencia de rutas para el despacho de órdenes. |
| 2021 – 2022 | Thoughtworks | Consultor en el equipo de plataforma de la mensajería Kafka sobre AWS de un cliente Fortune 500, con 99,99% de uptime. Terraform e IAM. |
| 2019 – hoy | PapagayoDev | Fundador de mi consultora de software, que opera día a día su equipo de 7 personas; aporto arquitectura en proyectos puntuales. |
| 2013 – 2021 | TRD Digital | Desarrollador backend y Tech Lead desde 2017. E-commerce para un grupo de restaurantes de 13 marcas. |

</details>

## Stack

TypeScript y Node.js (NestJS, Express), GraphQL y REST / OpenAPI; serverless y orientado a eventos en AWS y GCP; Kafka y Pub/Sub; PostgreSQL, MySQL, MongoDB, Redis y Elasticsearch; Terraform, Docker, GitHub Actions y GitLab CI; RAG, MCP y n8n.

## Próxima parada

Estoy abierto a roles remotos como **Tech Lead** o **Arquitecto de Software**, a tiempo completo o como contractor. Ecuador está en UTC-5 todo el año, así que mi jornada coincide con el horario laboral de EE. UU.

**Correo:** parciniega67@gmail.com
