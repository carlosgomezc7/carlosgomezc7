<p align="center">
  <img src="assets/banner.svg" alt="Carlos Gómez, Software Developer (junior to mid level): I build software from scratch to deployment, with LLMs, agents and MCP. Backend, cloud and AI tooling, built and shipped end to end." width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/carlosgomezc7/"><img src="https://img.shields.io/badge/LinkedIn-carlosgomezc7-005AD6?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Tijuana,_BC-0B1F3B?style=flat-square&logo=googlemaps&logoColor=00D4FF" alt="Tijuana, Baja California" />
  <img src="https://img.shields.io/badge/Español-native-0B1F3B?style=flat-square" alt="Spanish, native" />
  <img src="https://img.shields.io/badge/English-B1-0B1F3B?style=flat-square" alt="English, B1" />
</p>

## About

I'm a junior-to-mid level software developer who builds things from scratch and takes them all the way to deployment: backend services, websites, CLI tooling and AI integrations (LLMs, agents, skills and MCP servers), shipped on AWS and Cloudflare.

Before this I spent seven years in IT infrastructure (networks, Windows and Linux servers, backups, multi-site support), so I design with production in mind: where the code runs, how it fails and who maintains it. I'm currently completing a software engineering degree at CESUN University.

### How I work

- **Spec first.** I write down what "done" means before any code exists.
- **Checks on every change.** Type checking, builds and tests run before anything is called finished.
- **Security by default.** Signed sessions, rate limiting, secrets out of the repo, least privilege.
- **AI drafts, I own the result.** LLMs and agents speed up the typing; I review and understand every design decision and every line that ships.

## From scratch to deployment

| Stage | What I do |
| :--- | :--- |
| **Build** | Backend services and websites in Python and TypeScript, with typed models and tests. |
| **Ship** | Deploy to AWS and Cloudflare from the CLI, with automated CI/CD pipelines. |
| **Run** | Linux, containers, secrets management, rate limiting and backups. |
| **Automate** | LLM agents, skills and MCP servers that plug AI into real workflows. |

## Experience

<p align="center">
  <img src="assets/experience.svg" alt="Experience 2019 to 2026: Samsung Research Tijuana, Backend Support Engineer (2026); Gleco Medical, IT Support Engineer (2024 to 2026); LIMAC, Technical Support Coordinator (2023 to 2024); Arsalab, IT Support (2019 to 2022)." width="100%" />
</p>

<details>
<summary><b>Details</b></summary>
<br />

**Backend Support Engineer · Samsung Research Tijuana** · Jun 2026 – Nov 2026
- Resolved 100–120 level 2 tickets a month on the Samsung VXT cloud platform, in both cloud and on-premise environments.
- Deployed and operated services with containers on Linux.
- Ran QA on new releases before they shipped.

**IT Support Engineer · Gleco Medical** · Aug 2024 – May 2026
- Designed and built a complete site from zero: routers, switches (Ruijie, Ubiquiti), access points (Huawei, Ubiquiti), and Windows and Linux servers.
- Administered Windows Server: accounts, permissions and GPO.
- Set up the NAS + RAID backup strategy protecting 10 TB of data.
- Supported 500+ users across 30 medical units in several cities and two branches in Tijuana.
- Built data reports with Zoho Analytics and Power BI.

**Technical Support Coordinator · LIMAC** · Feb 2023 – Jul 2024
- Coordinated a team of 4 support technicians and ran the ticketing system.
- Installed, configured and updated operating systems and CONTPAQi (Accounting, Payroll, Commercial).

**IT Support · Arsalab** · Sep 2019 – Dec 2022
- Owned IT operations: workstations, printers, local network and internal systems.
- Managed inventory, maintenance records and vendor negotiations.

</details>

## Featured projects

Built from scratch: a client site in production, a second one about to launch, a product in beta and an open-source MCP server.

### 01 · Núcleo Jewelry — live

<img src="assets/project-nucleo-jewelry.svg" alt="Núcleo Jewelry, client web project, live: bilingual site for a jewelry CAD studio with an interactive 360° viewer. Cloudflare Pages, Tailwind v4, i18n, TypeScript." width="100%" />

**[nucleojewelry.com](https://nucleojewelry.com)** · Site for a studio that does jewelry CAD modeling, castable resin printing and master molds. Every design spins in 360° from its renders; the site detects the visitor's language and remembers the ES/EN choice.

<table>
  <tr>
    <td width="50%"><a href="assets/gallery/nucleo-home.jpg"><img src="assets/gallery/nucleo-home.jpg" alt="Núcleo Jewelry home: Your design, built from the core, with the 360° ring viewer" width="100%" /></a></td>
    <td width="50%"><a href="assets/gallery/nucleo-services.jpg"><img src="assets/gallery/nucleo-services.jpg" alt="Núcleo Jewelry services: CAD modeling, castable resin printing and master model molding" width="100%" /></a></td>
  </tr>
</table>

<p align="center"><img src="assets/gallery/nucleo-mobile.jpg" alt="Núcleo Jewelry on a phone, with bottom navigation and WhatsApp button" width="260" /></p>

### 02 · Don Enciso — in progress

<img src="assets/project-don-enciso.svg" alt="Don Enciso, client web project, in progress: private press-kit site for a music artist with access control and signed sessions. Cloudflare Workers, Durable Objects, TypeScript, Wrangler CLI." width="100%" />

Press kit for A&R, brands and venues, moving to the artist's own domain. The whole site sits behind an access code: HMAC-signed session cookies, media served only through the Worker, and a Durable Object that enforces exact per-IP login limits (I replaced Cloudflare's approximate rate limiter after it let 39 of 40 attempts through in production).

<table>
  <tr>
    <td width="50%"><a href="assets/gallery/don-enciso-access.jpg"><img src="assets/gallery/don-enciso-access.jpg" alt="Don Enciso access screen: Bienvenido al inicio de una historia" width="100%" /></a></td>
    <td width="50%"><a href="assets/gallery/don-enciso-home.jpg"><img src="assets/gallery/don-enciso-home.jpg" alt="Don Enciso home with the artist portrait and logo" width="100%" /></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/gallery/don-enciso-galeria.jpg"><img src="assets/gallery/don-enciso-galeria.jpg" alt="Don Enciso photo gallery section" width="100%" /></a></td>
    <td width="50%"><a href="assets/gallery/don-enciso-lanzamientos.jpg"><img src="assets/gallery/don-enciso-lanzamientos.jpg" alt="Don Enciso releases section with single covers" width="100%" /></a></td>
  </tr>
</table>

### 03 · Elevate intranet — beta, private code

<img src="assets/project-elevate.svg" alt="Elevate, intranet product in beta with private code: announcements, directory, documents and approval workflows, on-premise or cloud. Next.js, Supabase with row level security, Docker, Electron." width="100%" />

A company intranet that installs where the client wants it: on their own server with a guided Docker installer and daily backups, or in the cloud on a dedicated Supabase project. Announcements with read receipts, staff directory and org chart, versioned documents, configurable approval workflows, role-based permissions and a desktop app for Windows and Linux. Every change passes lint, type checks, tests, database tests and a production build. *The code is private; screenshots use sample data.*

<table>
  <tr>
    <td width="50%"><a href="assets/gallery/elevate-dashboard.jpg"><img src="assets/gallery/elevate-dashboard.jpg" alt="Elevate dashboard with activity counters and recent announcements" width="100%" /></a></td>
    <td width="50%"><a href="assets/gallery/elevate-directorio.jpg"><img src="assets/gallery/elevate-directorio.jpg" alt="Elevate staff directory with departments and roles" width="100%" /></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="assets/gallery/elevate-comunicados.jpg"><img src="assets/gallery/elevate-comunicados.jpg" alt="Elevate announcements with versions and read confirmations" width="100%" /></a></td>
    <td width="50%"><a href="assets/gallery/elevate-estructura_organizacional.jpg"><img src="assets/gallery/elevate-estructura_organizacional.jpg" alt="Elevate organizational structure" width="100%" /></a></td>
  </tr>
</table>

### 04 · VISION — open source MCP server

<a href="https://github.com/carlosgomezc7/vision"><img src="assets/project-vision.svg" alt="VISION, open source AI project: MCP server with 16 tools that guides AI agents through building client websites. Python, FastMCP, SQLite FTS5, agents and skills." width="100%" /></a>

**[github.com/carlosgomezc7/vision](https://github.com/carlosgomezc7/vision)** · A FastMCP server that gives AI agents a structured workflow for client websites: client intake and readiness scoring, W3C design tokens, WCAG contrast checks, DNS and go-live audits, and a searchable project memory in SQLite FTS5. 49 tests that run offline, CI on every push, Docker image and MIT license. Running it against my own production site caught a real soft-404 bug.

## Everything I've built

The code for these lives in private repositories; happy to walk through any of them.

| Area | Projects |
| :--- | :--- |
| **Websites in production** | [Next One IT](https://nextoneit.mx) (IT services company) · [Power Ingeniería](https://powering.nextoneit.mx) (engineering firm) · CTI Soluciones (agency site) |
| **AI and automation** | Content pipeline exposed over FastMCP (short-form video, subtitles, publishing) · J.A.R.V.I.S., a multi-repo project orchestrator CLI · English Teacher AI, a voice coach for IT professionals |
| **Desktop and 3D** | M4G, a parametric jewelry CAD suite in C# / .NET: Rhino 8 plugin, Avalonia desktop app with a 3D viewer and STL export |
| **Infrastructure and DevOps** | CI/CD pipeline for an internal directory API · AWS deployment with EC2, VPC and S3 · automated SQL Server backups |
| **Computer science** | Data structures (stacks, queues, lists, order management) · search algorithms (flight search) · OOP in Java (vehicles, library system) · Tkinter learning platform with JSON persistence |

## Skills

| Area | Tools and knowledge |
| :--- | :--- |
| **Development** | Backend and web · Python · TypeScript · SQL Server · software testing · Git |
| **AI** | LLMs · agents · skills · MCP servers (Python / FastMCP, Cloudflare) · VS Code, Antigravity |
| **Cloud and deploy** | AWS (EC2, S3) · Cloudflare Workers and Pages · CLI tooling · Linux · Docker · CI/CD |
| **Infrastructure and networks** | LAN, TCP/IP · routers, switches and APs (Ruijie, Ubiquiti, Huawei) · structured cabling · VPN · CCTV |
| **Servers** | Windows Server (Active Directory, GPO, DHCP/DNS) · Linux · Hyper-V |
| **NAS and backups** | RAID · data recovery · Synology, Ugreen, QNAP |
| **Data** | Power BI · Zoho Analytics |

<details>
<summary><b>🇲🇽 En español</b></summary>
<br />

Soy **Carlos Alberto Gómez Cisneros**, de Tijuana. Soy desarrollador de software de nivel junior a medio: construyo cosas desde cero y las llevo hasta el despliegue (backend, sitios web, herramientas de CLI e integraciones de IA con LLMs, agentes, skills y servidores MCP) en AWS y Cloudflare.

Antes pasé 7 años en infraestructura de TI (redes, servidores Windows y Linux, respaldos y soporte multisede), así que diseño pensando en producción. Actualmente termino la ingeniería en desarrollo de software en CESUN.

La IA escribe borradores; las decisiones y la revisión de cada línea que se publica son mías.

¿Tienes un proyecto web o quieres automatizar algo en tu empresa? Escríbeme por [LinkedIn](https://www.linkedin.com/in/carlosgomezc7/).

</details>

---

<p align="center"><sub>Open to roles and collaborations in software engineering, AI tooling and IT infrastructure.</sub></p>
