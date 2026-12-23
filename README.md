<img src="./assets/banner.svg" alt="Software Engineer. AI and LLM systems, automation, backend." width="100%">

# Software engineer building AI and LLM systems

I build software that puts language models to work: assistants that answer from real content, automations that take over repetitive steps, and the APIs, queues and databases that keep both dependable.

The problems I like most sit where a model meets a real business process. The output has to be checked, a failure needs somewhere safe to land, and someone has to be able to maintain it next year.

## About me

I'm a software engineering student specializing in artificial intelligence and LLMs, based in Abuja, Nigeria. I also run [NexCove](https://www.nexcove.xyz), a small engineering studio that helps businesses adopt software and automation they will actually use.

Most of my work is backend-first: data models, payments, background jobs and access control. I bring the same habits to AI. A model call is a dependency like any other, so it gets limits, a fallback and a clear reason to be there.

I'm working toward deep expertise in modern AI systems, and I would rather show that through working code than claim it.

## Technical expertise

| Area | Tools |
| :--- | :--- |
| **Programming languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-21262D?style=flat-square&logo=typescript&logoColor=E6EDF3) ![JavaScript](https://img.shields.io/badge/JavaScript-21262D?style=flat-square&logo=javascript&logoColor=E6EDF3) ![Python](https://img.shields.io/badge/Python-21262D?style=flat-square&logo=python&logoColor=E6EDF3) ![SQL](https://img.shields.io/badge/SQL-21262D?style=flat-square) |
| **AI and machine learning** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-21262D?style=flat-square&logo=scikitlearn&logoColor=E6EDF3) ![LightGBM](https://img.shields.io/badge/LightGBM-21262D?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-21262D?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-21262D?style=flat-square&logo=numpy&logoColor=E6EDF3) ![pandas](https://img.shields.io/badge/pandas-21262D?style=flat-square&logo=pandas&logoColor=E6EDF3) |
| **LLM engineering** | ![LLM APIs](https://img.shields.io/badge/LLM%20APIs-21262D?style=flat-square) ![Streaming](https://img.shields.io/badge/Streaming-21262D?style=flat-square) ![Prompt caching](https://img.shields.io/badge/Prompt%20caching-21262D?style=flat-square) ![Grounded answers](https://img.shields.io/badge/Grounded%20answers-21262D?style=flat-square) |
| **AI frameworks and tooling** | ![Optuna](https://img.shields.io/badge/Optuna-21262D?style=flat-square&logo=optuna&logoColor=E6EDF3) |
| **Backend engineering** | ![Node.js](https://img.shields.io/badge/Node.js-21262D?style=flat-square&logo=nodedotjs&logoColor=E6EDF3) ![NestJS](https://img.shields.io/badge/NestJS-21262D?style=flat-square&logo=nestjs&logoColor=E6EDF3) ![Express](https://img.shields.io/badge/Express-21262D?style=flat-square&logo=express&logoColor=E6EDF3) ![FastAPI](https://img.shields.io/badge/FastAPI-21262D?style=flat-square&logo=fastapi&logoColor=E6EDF3) ![Next.js](https://img.shields.io/badge/Next.js-21262D?style=flat-square&logo=nextdotjs&logoColor=E6EDF3) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-21262D?style=flat-square&logo=postgresql&logoColor=E6EDF3) ![Redis](https://img.shields.io/badge/Redis-21262D?style=flat-square&logo=redis&logoColor=E6EDF3) ![Supabase](https://img.shields.io/badge/Supabase-21262D?style=flat-square&logo=supabase&logoColor=E6EDF3) ![Prisma](https://img.shields.io/badge/Prisma-21262D?style=flat-square&logo=prisma&logoColor=E6EDF3) |
| **Cloud and DevOps** | ![Docker](https://img.shields.io/badge/Docker-21262D?style=flat-square&logo=docker&logoColor=E6EDF3) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-21262D?style=flat-square&logo=githubactions&logoColor=E6EDF3) ![Nginx](https://img.shields.io/badge/Nginx-21262D?style=flat-square&logo=nginx&logoColor=E6EDF3) ![Prometheus](https://img.shields.io/badge/Prometheus-21262D?style=flat-square&logo=prometheus&logoColor=E6EDF3) ![Vercel](https://img.shields.io/badge/Vercel-21262D?style=flat-square&logo=vercel&logoColor=E6EDF3) |
| **Automation and integration** | ![n8n](https://img.shields.io/badge/n8n-21262D?style=flat-square&logo=n8n&logoColor=E6EDF3) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-21262D?style=flat-square&logo=whatsapp&logoColor=E6EDF3) ![Celery](https://img.shields.io/badge/Celery-21262D?style=flat-square&logo=celery&logoColor=E6EDF3) ![BullMQ](https://img.shields.io/badge/BullMQ-21262D?style=flat-square) |
| **Development tools** | ![Git](https://img.shields.io/badge/Git-21262D?style=flat-square&logo=git&logoColor=E6EDF3) ![pnpm](https://img.shields.io/badge/pnpm-21262D?style=flat-square&logo=pnpm&logoColor=E6EDF3) ![Vitest](https://img.shields.io/badge/Vitest-21262D?style=flat-square&logo=vitest&logoColor=E6EDF3) ![Playwright](https://img.shields.io/badge/Playwright-21262D?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-21262D?style=flat-square&logo=pytest&logoColor=E6EDF3) |

## Areas of focus

- **LLM-powered applications** that answer from known sources and say so when they don't know
- **Autonomous agents** with narrow tools, clear permissions and a human approving what matters
- **Intelligent automation** that connects the apps a team already uses
- **Scalable backend services** with sound data models, queues and tests
- **AI in business operations**, starting from the process and not the model
- **Emerging AI architectures**, tested on real tasks before I trust them

## Featured projects

### Ask NexCove

An AI assistant that answers visitors' questions about the studio using only the site's own content.

- **Problem:** visitors want a quick answer, and a general chatbot will invent services and prices.
- **How it works:** an LLM streams answers grounded in the site's content, with prompt caching and per-visitor rate limits. If the model is unavailable, keyword search over the same content answers instead.
- **Built with:** TypeScript, Next.js, LLM API
- **Links:** [Website](https://www.nexcove.xyz) · Source is private

### Trade Bot

A research platform that tests Bitcoin and gold trading strategies and paper trades only the ones that hold up.

- **Problem:** most backtests flatter the strategy. This one is built to reject it.
- **How it works:** walk-forward validation, an untouched holdout set and an independent risk manager that can veto any trade. So far it has tested 150 strategies and approved none, and [the results say why](https://github.com/m-ambursa/trade-bot/blob/main/docs/RESULTS.md).
- **Built with:** Python, FastAPI, Celery, scikit-learn, LightGBM, PostgreSQL, Redis, Next.js, Docker
- **Links:** [Repository](https://github.com/m-ambursa/trade-bot) · Runs locally, no public demo

### Servora

A Nigerian digital-services platform for airtime, data, bills and assisted registrations, on WhatsApp and the web.

- **Problem:** many customers would rather finish a purchase inside a WhatsApp chat than install another app.
- **How it works:** a modular NestJS backend with a double-entry ledger, background jobs and swappable payment and service providers, plus customer and admin web apps. The design decisions are [written down](https://github.com/m-ambursa/servora/tree/main/docs/architecture/adr).
- **Built with:** TypeScript, NestJS, Prisma, PostgreSQL, Redis, BullMQ, Next.js, Docker
- **Links:** [Repository](https://github.com/m-ambursa/servora) · Built and tested, not yet deployed

<!-- PROJECT TEMPLATE: copy above this comment, fill in every line, delete what doesn't apply.

### PROJECT_NAME

ONE_SENTENCE_DESCRIPTION

- **Problem:** WHO_HAS_THE_PROBLEM_AND_WHAT_IT_IS
- **How it works:** THE_ENGINEERING_DECISION_WORTH_READING_ABOUT
- **Built with:** TECH, TECH, TECH
- **Links:** [Repository](https://github.com/m-ambursa/REPO_NAME) · [Live demo](https://DEMO_URL)
-->

## GitHub activity

<!-- These cards are files in this repository, refreshed daily by .github/workflows/profile-stats.yml.
     If a refresh fails, the last good version stays in place. -->
<p>
  <img src="./profile/stats.svg" alt="GitHub contribution statistics">
  <img src="./profile/top-langs.svg" alt="Most used languages in public repositories">
  <img src="./profile/streak.svg" alt="Contribution streak">
</p>

![Profile views](https://komarev.com/ghpvc/?username=m-ambursa&style=flat-square&color=21262D&label=Profile+views)

## Currently exploring

- **Advanced LLM engineering:** retrieval-augmented generation, evaluation, structured output
- **Agentic AI:** tool use, multi-agent coordination, approval steps
- **AI infrastructure:** serving open models, observability, cost and latency
- **Scalable architecture:** event-driven design, queues, failure isolation

## Engineering philosophy

> Understand the problem first. Choose the simplest architecture that will still make sense in a year. Use AI where it earns its place, measure whether it works, and leave behind something the next person can maintain.

## Connect with me

<!-- To show LinkedIn, email or a personal website, fill in the line and move it out of this comment:
- **LinkedIn:** [YOUR_LINKEDIN_HANDLE](https://www.linkedin.com/in/YOUR_LINKEDIN_HANDLE)
- **Email:** [YOUR_EMAIL](mailto:YOUR_EMAIL)
- **Website:** [YOUR_WEBSITE](https://YOUR_WEBSITE)
-->
- **GitHub:** [@m-ambursa](https://github.com/m-ambursa)
- **X:** [@aambursaf](https://x.com/aambursaf)
