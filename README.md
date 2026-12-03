<div align="center">

# Hi, I'm Subhash Kumar Yadav 👋

**Final-Year B.Tech Information Technology Student · Aspiring Software Engineer**

I build practical web applications, backend APIs, database-backed workflows, and AI-powered assistants. My interests include software development, backend engineering, databases, and Generative AI integrations.

[![GitHub](https://img.shields.io/badge/GitHub-subhash446-181717?logo=github&logoColor=white)](https://github.com/subhash446)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/subhash-kumar-yadav)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white)](mailto:subhashyadav25177@gmail.com)

</div>

---

## 👨‍💻 About Me

- 🎓 Final-year **B.Tech in Information Technology** student at **Noida Institute of Engineering and Technology (NIET), Greater Noida**.
- 💻 Interested in building useful software with JavaScript, backend APIs, and SQL/NoSQL databases.
- 🤖 Have worked on integrating Google Gemini into web applications and a WhatsApp support assistant.
- 🔐 Familiar with practices such as request validation, JWT authentication, parameterized SQL queries, and environment-based configuration.
- 🎯 Preparing for entry-level **Software Developer / Software Engineer** opportunities.

## 🛠️ Technical Skills

| Category | Technologies |
|---|---|
| **Languages** | Java, JavaScript, SQL |
| **Frontend** | HTML5, CSS3, Tailwind CSS |
| **Backend & APIs** | Node.js, Express.js, REST APIs, JSON, Webhook integrations |
| **AI & LLM integration** | Google Gemini API, LLM API integration, prompt engineering |
| **Databases** | MySQL, MongoDB, Mongoose |
| **Security practices** | JWT authentication, input validation, parameterized SQL queries, CORS, HTML escaping |
| **Tools** | Git, GitHub, VS Code, Postman |

## 🚀 Featured Projects

### 1. [AI Market Intelligence Agent](https://github.com/subhash446/ai-market-intelligence-agent)

*(Previously Business Market Monitor · Release v3.2.0)*

A full-stack raw-material procurement intelligence platform that tracks market prices, benchmarks supplier quotes, and turns market signals into grounded procurement recommendations.

**Highlights**
- Automated cron ingestion pipelines for EIA global crude benchmarks, Agmarknet Indian mandi prices, GNews, and live ECB USD/INR FX rates, plus idempotent CSV bulk price uploads.
- Live USD/INR landed-cost import parity normalization and an auditable Procurement Savings ROI tracker (no double counting, no synthetic numbers).
- 1–4 hop supply-chain impact graph built with MySQL recursive CTEs (`WITH RECURSIVE`).
- Grounded Gemini API procurement recommendations (`ACCELERATE_PURCHASE`, `DELAY_PURCHASE`, `MAINTAIN_BUFFER`, `MONITOR_ONLY`) using Structured Data RAG: verified SQL data first, untrusted-data prompt-injection boundaries, strict JSON schema validation, and staleness downgrades.
- Inventory-aware reorder engine (days-of-cover math, storage capping, and a `BUY_MINIMUM_BRIDGE` factory-uptime override) and news impact scoring feeding 14d/30d directional price bands.
- Two-way WhatsApp Quote Copilot: deterministic supplier quote parser with benchmark/parity variance and counter-offer bands, a Meta WhatsApp Cloud API webhook with fail-closed HMAC-SHA256 verification and `wamid` idempotency, plus scheduled Email (Brevo) and WhatsApp alerts and morning digests.
- Native Node `crypto` RS256 Google OAuth (cached Google JWKs) and 6-digit SHA-256 Email OTP login via Brevo (10-minute expiry, 45-second cooldown, 5-attempt lockout).
- Multi-user workspace RBAC (`OWNER`, `PURCHASE_MANAGER`, `VIEWER`) with single-use SHA-256 invite tokens.
- 36 idempotent MySQL migrations with a checksum-verified ledger and advisory locks, using raw parameterized SQL (no ORM).
- 1,127+ automated tests (Jest backend tests and frontend SSR/unit tests) running in GitHub Actions CI (Node 20/22 matrix) with lint, build, and git hygiene checks, plus automated deployment to Render and Cloudflare Pages.
- React 19 + Vite 8 frontend with a zero-dependency Obsidian-Zinc design system (WCAG AA contrast, deterministic SSR, 360px mobile parity) and interactive SVG chart scrubbing.

**Tech stack:** React · Vite · Node.js · Express.js · MySQL 8 · Google Gemini API · Meta WhatsApp Cloud API · Brevo · Google OAuth 2.0 · Jest · GitHub Actions

**Deployment:** Frontend on Cloudflare Pages · API on Render · Database on Aiven MySQL

[**Live Web Application →**](https://business-market-monitor.pages.dev/) · [**View repository →**](https://github.com/subhash446/ai-market-intelligence-agent)

### 2. [Bellecure Web Application](https://bellecure.co.in)

A business website for **Bellecure Agro Food & Co.**, a packaged drinking water brand. My resume records my role as **Full-Stack Developer (Volunteer)** from January to March 2026. The live website currently receives approximately **15 customer inquiries per day**.

**Highlights**
- Product showcase for 250 ml, 500 ml, and 1 L bottles.
- Customer and distributor inquiry workflows with client-side and server-side validation.
- Email notifications through Resend and WhatsApp communication for inquiries.
- Google Gemini-powered customer-support assistant for English, Hindi, and Hinglish, with fallback responses when the API is unavailable.
- Diagnosed and fixed API, email-delivery, and quota issues to improve reliability.
- REST APIs and MongoDB/Mongoose data storage for inquiries and chat interactions.
- Protected admin access, centralized error handling, and CORS configuration.

**Tech stack:** HTML5 · CSS3 · JavaScript · Tailwind CSS · Node.js · Express.js · MongoDB · Mongoose · Resend · Google Gemini API

[**Live Web Application →**](https://bellecure.co.in) · [**View repository →**](https://github.com/subhash446/Bellecure-Website)

### 3. [AI-Powered WhatsApp FAQ Assistant](https://github.com/subhash446/Whatsapp-AI-FAQ-Chatbot)

An AI-enabled WhatsApp support assistant that processes incoming messages, generates conversational responses, and stores message data for review.

**Highlights**
- Twilio WhatsApp Sandbox webhook integration for receiving and responding to messages.
- Google Gemini integration for AI-generated FAQ responses and conversation context.
- MongoDB/Mongoose persistence for message and conversation data.
- React-based admin dashboard with message review and analytics views.
- Request validation, error handling, and a fallback mode for development when external services are unavailable.

**Tech stack:** Node.js · Express.js · Twilio · Google Gemini API · MongoDB · Mongoose · React

[**View repository →**](https://github.com/subhash446/Whatsapp-AI-FAQ-Chatbot)

## 🎓 Education

**B.Tech — Information Technology**  
Noida Institute of Engineering and Technology (NIET), Greater Noida  
2023–2027

## 🏅 Certifications & Achievements

- **Introduction to Generative AI** — Google Cloud (Simplilearn SkillUP)
- **Java Programming Fundamentals** — Infosys Springboard
- **MongoDB Certification Series** — CRUD, Atlas
- **Introduction to Cybersecurity** — Cisco Networking Academy
- Led a team of **five students** in Smart India Hackathon (SIH) to design a technology solution for a real-world problem.
- Solved **200+ DSA problems** across LeetCode and GeeksforGeeks.

## 🌱 Currently Focusing On

- Strengthening Data Structures and Algorithms.
- Building reliable backend services and REST APIs.
- Improving database design and software engineering practices.
- Exploring practical applications of Generative AI and LLM integrations.

## 🤝 Connect With Me

- **LinkedIn:** [linkedin.com/in/subhash-kumar-yadav](https://linkedin.com/in/subhash-kumar-yadav)
- **Email:** [subhashyadav25177@gmail.com](mailto:subhashyadav25177@gmail.com)
- **GitHub:** [github.com/subhash446](https://github.com/subhash446)
- **Portfolio:** [https://subhash-dev.pages.dev/](https://subhash-dev.pages.dev/)


## 📊 GitHub Activity

<div align="center">

### Contribution Streak

<img src="https://streak-stats.demolab.com?user=subhash446&theme=tokyonight&hide_border=true" alt="Subhash's GitHub contribution streak" height="180" />

</div>


<div align="center">

*Learning continuously · Building practical software · Solving real-world problems*

</div>
