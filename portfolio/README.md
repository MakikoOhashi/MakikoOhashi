<img align="right" width="22%" src="assets/back.png" alt="">

# Makiko Ohashi

Full-stack Web Developer

TypeScript / React / Next.js / Node.js

Formerly worked in international trade operations, where I saw firsthand how operational workflows and legacy systems affect day-to-day business.

I now build and maintain production web applications for clients, while developing my own products around problems I have encountered in real-world operations.

## Professional Experience

Production web application development, maintenance, and third-party integrations for SaaS and business systems.

- **SaaS & Business Systems** — Ongoing feature development, maintenance, authentication, database operations, and production improvements for React / TypeScript applications.
- **Payment Integrations** — Implementation and maintenance of payment flows using Stripe and PayPal, including webhooks and production operations.
- **Third-party Integrations** — Integration of external services including Zoom Meeting SDK, LINE, Shopify, and AI APIs.
- **Backend & Infrastructure** — API and data-layer development using Node.js, Fastify, PostgreSQL, Supabase, Cloudflare Workers, and D1.
- **Shopify Development** — Store builds, theme customization, application development, and operational improvements for merchants.

### Client Work

- **Recipe Platform for a Food Manufacturer** — Ongoing development and operations for a recipe platform built with Next.js and Supabase: admin tooling for content areas, related-product linking, and staging/production verification for a Japanese food manufacturer's web service.
- **AI-Assisted Tax Filing Checks (Accounting SaaS)** — Building an AI-assisted checking workflow for tax filing documents — format validation, AI review steps, and confirmation documents — delivered as a Cloudflare-based web application.
- **Matching Platform with Payments** — Feature development and production operations for a consumer matching platform, including payment flows with Stripe and PayPal, webhooks, and ongoing improvements.
- **Beauty Salon Operations System** — Development support and operations for a beauty salon business system, including customer management workflows and day-to-day operational tooling.

## Products

Shopify App / iOS apps / LINE learning service

## Inbound Tracking

**Origin:**Small import merchants struggle to track in-transit inventory; existing ERP tools are too heavy for their scale.

**Purpose:**Built a Shopify app to automatically track shipments using trade documents and sync inventory on warehouse arrival.

Shopify app for merchants importing goods.

Tracks in-transit inventory using trade documents,

syncs to Shopify on warehouse arrival.

Live on [App Store](https://apps.shopify.com/tracktoinventory?locale=en). Featured on [TSUN.ec](https://tsun.ec/en/blogs/articles/about-track-to-inventory).

`Remix` `Node.js` `Supabase` `TypeScript`

[GitHub](https://github.com/MakikoOhashi/track-to-inventory) · [Launch App](https://apps.shopify.com/tracktoinventory?locale=en)

[![Inbound Tracking](assets/Inbound.png)](https://apps.shopify.com/tracktoinventory?locale=en)

## WAKARUMADE - iOS Math Learning App

Winning a hackathon prize encouraged me to keep developing WAKARUMADE.

A comprehension-first math learning app now available on iOS.

Built to help children understand step-by-step reasoning, not just memorize answers.

The native iOS version uses on-device OCR and a teacher-style chat flow to turn printed math problems into guided learning conversations.

Started as a solo project for [Hack This Fall](https://devfolio.co/projects/wakarumade-f890) and evolved through rapid iteration with real user feedback. The app adjusts difficulty in real time based on student performance.

Available on the [App Store](https://apps.apple.com/jp/app/%E3%82%8F%E3%81%8B%E3%82%8B%E3%81%BE%E3%81%A7/id6760085401). Built for [Hack This Fall](https://devfolio.co/projects/wakarumade-f890).

🏆 Selected for Hacker House and Demo Day as one of the top finalist projects from the month-long hackathon.

`SwiftUI` `Supabase` `Gemini`

[App Store](https://apps.apple.com/jp/app/%E3%82%8F%E3%81%8B%E3%82%8B%E3%81%BE%E3%81%A7/id6760085401) · [GitHub](https://github.com/MakikoOhashi/wakarumade)

![WAKARUMADE](assets/Wakarumade-ios.png)

## 管理業務コーチング

Learners preparing for Japan’s condominium management supervisor exam (管理業務主任者試験) can practice with past questions in the [web app](https://coaching-company-next.pages.dev/).

The web app also has a dedicated entry point for AI agents. Its [guide for AI agents](https://coaching-company-next.pages.dev/agent) and [`llms.txt`](https://coaching-company-next.pages.dev/llms.txt) explain how to work through a question with a learner, one answer choice at a time. I wrote about building the read-only API with Cloudflare Workers and D1 in this [technical article](https://reedge-media.rewired.jp/posts/cloudflare-workers-agent-service).

Separately, I built a [LINE app](https://line.me/R/ti/p/@291zgona) that sends one four-choice question each day. Learners answer in the chat and can open the web app from the LINE menu.

| Web app with an AI-agent entry point | Daily quiz on LINE |
| :---: | :---: |
| <img src="assets/coaching-web.png" width="330" alt="Web app with the link to the AI agent guide"> | <img src="assets/coaching-line.png" width="330" alt="Daily quiz in LINE with a menu link to the web app"> |

## Trade Shelf Agent (Hackathon Project)

AI operational assistant for trade and logistics workflows, built to organize shipment, invoice, and trade-document states while handling ambiguous operational inquiries from sales teams.

Designed around relationship resolution across Shipment / Invoice / SI records, with Slack and web inputs feeding a unified workflow layer backed by Azure OpenAI.

Explored human-in-the-loop approvals, activity trace design, and auditability patterns for operational AI systems. Built for Microsoft Agent Hackathon 2026.

[GitHub](https://github.com/MakikoOhashi/trade-shelf-agent) · [Live Demo](https://trade-shelf-agent-web-eng2hrd9cnbadsck.japanwest-01.azurewebsites.net/) · [Demo Video](https://www.youtube.com/watch?v=f34dxzyMoKc) · [Zenn Article](https://zenn.dev/kimadev/articles/557c4ba398a5e2)

<details>
<summary>Other published apps</summary>

## Pocket Shiroiro - iOS Bookkeeping App

A lightweight bookkeeping app for Japanese sole proprietors.

Built to make white-tax-return bookkeeping simple: users can record income and expenses, categorize transactions, and save their data directly to their own Notion database.

The app focuses on practical solo-business workflows rather than full accounting software complexity.

Available on the [App Store](https://apps.apple.com/jp/app/pocket-shiroiro/id6777675053). Includes a [Notion template](https://www.notion.com/ja/templates/pocket-shiroiro?clientBuildTarget=client) for saving bookkeeping data.

`SwiftUI` `Notion API` `Cloudflare Workers` `StoreKit`

[App Store](https://apps.apple.com/jp/app/pocket-shiroiro/id6777675053) · [Notion Template](https://www.notion.com/ja/templates/pocket-shiroiro?clientBuildTarget=client)

![Pocket Shiroiro](assets/PocketShiroiro-ios.png)

</details>

### More Projects

Additional apps and small tools I've built across web, iOS, Shopify, and business workflows.


<details>
<summary>Experiments</summary>


### Deterministic Forecasting Backend (Hackathon Project)

Backend-only forecasting prototype that separates deterministic demand calculations from AI-generated explanations.

This section focuses on backend design experiments — a concise log of architecture and reproducibility checks.

[GitHub](https://github.com/MakikoOhashi/Forecast-Ready) · [Demo Video](https://youtu.be/wwGYLxHi4lw) · [Certificates](https://makikoohashi.github.io/docs/Motia_Certificates.pdf)

### Ruidaichan – AI-to-PDF Math Worksheet Generator (iOS + Server)

iOS-native app that generates printable A4 math worksheets from photographed problems.

**Key features:**

- Free-tier quota enforcement with Redis (monthly caps, atomic Lua)
- Privacy-first design (no image retention, minimal identifiers)
- Designed to pass App Store review with minimal UX friction

**Status:** Available on the App Store

[App Store](https://apps.apple.com/jp/app/id6759811359) · [GitHub (Server)](https://github.com/MakikoOhashi/ruidaichan-api)

### MentorHQ – AI Learning OS (Hackathon Project)

AI-powered learning workspace that builds a learner model from observations made during study sessions, rather than simply evaluating correct and incorrect answers.

**Key features:**

- Observation-first learner modeling
- AI Coach Team (Reading / Memory / Pattern / Review)
- Daily Review and Tomorrow Plan generation
- Optional learner chat that also becomes part of the learner model

Built with Next.js, React, TypeScript, Firestore, and Gemini.

**Status:** Built for Findy AI Hackathon 2026.

[GitHub](https://github.com/MakikoOhashi/mentorHQ) · [Demo Video](https://youtu.be/eRULBU8svRM) · [Proto Pedia](https://protopedia.net/prototype/8775)

### Coaching Company Ops (Hackathon Project)

AI coaching product for the Japanese Management Operations Supervisor Exam, paired with a company-side operations layer that reviews learner progress and decides when to adjust plans or escalate.

Built as a lightweight product on Cloudflare Pages and Workers, with Supabase for question/session data and Airia for company-side decision workflows.

Explored how to separate learner-facing coaching from operational intelligence while making AI-run company decisions visible in the UI.

[Live Demo](https://coaching-company-next.pages.dev/) · [GitHub](https://github.com/MakikoOhashi/coaching-company) · [Demo Video](https://www.youtube.com/watch?v=ryLPaiVdb6Y) · [DevPost](https://devpost.com/software/coaching-company-ops) · [Airia Agent](https://community.airia.ai/import-agent/CUmyXGjL4IrFhDEcjQznpq2epY8nbHSU3qyYLepa2SY)

### Natural Language Workflow Automation (Hackathon Project)

Explored natural-language-driven workflow automation for operational tasks.

Learned the limits of language interfaces in multi-step business processes.

Did not continue as a backend-first system.

[GitHub](https://github.com/MakikoOhashi/sales-reservation-agent) · [Demo Video](https://www.youtube.com/watch?v=sz1uaFGe8ds) · [Certificate](https://makikoohashi.github.io/docs/AI_Agents.pdf)

### Stable Difficulty Generation Engine (Hackathon Project)

Evaluation-first AI generation demo that audits and controls inference questions across difficulty and reasoning dimensions.

**Difficulty axes:** L / S / A / R

**States:** Explicit accept / soft-accept / reject

Built for DigitalOcean Hackathon

[GitHub](https://github.com/MakikoOhashi/deterministic-ai-control-engine) · [Live Demo](https://deterministic-ai-control-engine-dkcf4.ondigitalocean.app/) · [Demo Video](https://youtu.be/GpsubMHJziE) · [DevPost](https://devpost.com/software/deterministic-ai-control-engine)

### Audit Risk Forecast Tracker (Hackathon Project)

Simulates tax audit trigger questions from spreadsheet-based bookkeeping data using Gemini.

**Infra:** Gemini (reasoning) + Google Sheets (source of truth) + Firebase (non-authoritative cache), with demo/prod isolation

Built for Gemini3 Hackathon

[GitHub](https://github.com/MakikoOhashi/Gemini-Expense-Tracker) · [Demo Video](https://youtu.be/c9D62P5rvTc) · [DevPost](https://devpost.com/software/gemini-powered-expense-tracker)

### Pencil Stuck Marker (Hackathon Project)

Behavior-aware AI intervention system for pen-based learning on iPad.

Detects hesitation patterns and triggers optional, non-solution nudges without content understanding.

**Signals:** Stall time / Write–erase loops

**States:** Observe / Suggest / Withdraw

**Infra:** Swift + Vision Agents + Python (FastAPI) + Gemini

Built for WeMakeDevs Vision Hackathon

[GitHub](https://github.com/MakikoOhashi/pencil-stuck-marker) · [Demo Video](https://www.youtube.com/watch?v=FxaYav5PJaU) · [Certificate](https://makikoohashi.github.io/docs/VisionAgents.pdf)

</details>

## Skills

### Frontend

React / Next.js / Remix / TypeScript / SwiftUI

### Backend & Data

Node.js / Fastify / Supabase / PostgreSQL / Cloudflare Workers / D1

### Integrations

Stripe / PayPal / Shopify API / Zoom Meeting SDK / LINE API / Notion API / Gemini API

### Development & Operations

GitHub Actions / Vercel / AWS Amplify / Sentry

## About

I build and maintain production web applications, with a focus on practical business workflows, integrations, and lightweight systems.

© 2026 MakikoOhashi

[GitHub](https://github.com/MakikoOhashi) · [Email](mailto:ohashinaomaki@gmail.com)
