<div align="center">

<img src="./assets/hero.svg" alt="Clement Samuel, senior software engineer in Lagos, Nigeria. Open to senior roles. Projects: KudiSMS, Alkebulan, Findale, Miha, Laurette AI, bbtLMS, Superfan and Noorah." width="100%" />

<a href="https://linkedin.com/in/thesamclem"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> <a href="https://github.com/TheSamclem"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

**[about](#about)** · **[production work](#production-work)** · **[AI projects](#ai-projects)** · **[stack](#stack)** · **[activity](#activity)** · **[contact](#contact)**

</div>

## about

I'm Clement Samuel, a senior software engineer in Lagos, Nigeria. I work mostly in Go and TypeScript, and I run what I build: Ubuntu VPSes, Docker Compose stacks, nginx, systemd, and Prometheus + Grafana monitoring.

Most of my work is production software for Nigerian businesses: KudiSMS (a CPaaS for SMS, OTP and voice/IVR), Findale (loan management), and Miha (retail POS and self-checkout). In parallel I'm building Alkebulan, an open-source language AI stack for African languages that starts with Yoruba speech.

A typical week is Go services and Next.js front ends, schema and query work in Postgres, queue plumbing in RabbitMQ, FreeSWITCH work when voice is involved, and an SSH session into the box when something misbehaves.

## production work

### KudiSMS

Nigerian CPaaS covering SMS, OTP, voice and IVR. Voice flows run on FreeSWITCH ESL with legacy Asterisk still integrated; the platform is Go services and a Next.js dashboard over Postgres, Redis and RabbitMQ. I maintain the production deployment myself on an Ubuntu VPS.

`Go` · `Next.js` · `PostgreSQL` · `Redis` · `RabbitMQ` · `FreeSWITCH ESL` · `Asterisk` · `Docker Compose` · `nginx` · `Prometheus` · `Grafana`

<details>
<summary><b>Infra and telephony notes</b></summary>

- Telephony: FreeSWITCH ESL for voice/IVR; legacy Asterisk endpoints still in the loop.
- Deploy: Docker Compose services on an Ubuntu VPS, nginx in front, systemd units, Certbot-managed TLS.
- Monitoring: Prometheus and Grafana, with the key metrics surfaced inside the admin dashboard.
- Data: Postgres for application state, Redis for cache and short-lived state, RabbitMQ between services.

</details>

### Findale

Loan management platform running in production at [app.findale.com.ng](https://app.findale.com.ng). It covers customer records, the loan lifecycle, repayments and admin views, built as a Next.js front end on an Express + Prisma + Postgres API and deployed on its own VPS.

`Next.js` · `Express` · `Prisma` · `PostgreSQL`

### Miha

Retail point of sale and customer self-checkout for a shop: admin dashboard, storefront, payments and barcode scanner in one system. Next.js 16 front end with an Express + Prisma backend, checked so mobile browsers behave like desktop Chrome.

`Next.js 16` · `React` · `Express` · `Prisma`

### bbtLMS

Learning management system built as a monorepo: a Go API and one Next.js portal shared by admins, tutors and students.

`Go` · `Next.js`

### Superfan (shortchase)

Gamified fan-quiz app. Timed quiz sessions, a once-a-day login streak, and an animated end-of-quiz results modal with time-spent and questions-answered stats. Next.js 16 and React 19.

`Next.js 16` · `React 19`

### Noorah

Corporate website with a Supabase-backed admin panel for content management, plus a floating AI chat widget for visitor questions.

`Next.js` · `Supabase`

These are private repos. The code that is public from earlier work is in the next section.

## AI projects

### Alkebulan

**Unified language AI platform for Africa**, and the project I'm most focused on right now. African languages carry tone marks, sub-dot vowels (`ẹ`, `ọ`, `ṣ`), syllabic nasals and complex morphology that most Western NLP tooling mishandles, so Alkebulan is built around those from the start.

It's a Python monorepo of six installable packages on a shared core: a language registry, speech synthesis, NLP, translation, speech recognition, and a FastAPI gateway that exposes everything with OpenAPI docs.

- **Yoruba text-to-speech.** A concatenative engine assembled from a hand-recorded syllable corpus: 18 consonant groups × 7 vowels (including `ẹ` and `ọ`), nasal syllables and standalone consonants. The three Yoruba tones were verified acoustically by measuring fundamental frequency: high ≈ 233 Hz, mid ≈ 215 Hz, low ≈ 206 Hz.
- **African-language NLP.** Normalisation that keeps tone marks and sub-dot vowels intact, a Yoruba syllabifier, and BCP-47 language metadata (native names, scripts, capabilities) in the registry.
- **Status.** `core`, `tts`, `nlp` and `api` work today; `translate` and `asr` are interfaces waiting on model work. Igbo and Hausa data directories are next. Python 3.10+, pytest suites for every package, MIT licensed.

<details>
<summary><b>Package layout</b></summary>

| Package | What it does | Status |
| :--- | :--- | :--- |
| `alkebulan-core` | Language registry (BCP-47), audio buffers, config, shared types | Working |
| `alkebulan-tts` | Speech synthesis: Yoruba concatenative engine, neural backends | Working |
| `alkebulan-nlp` | Tone-preserving normaliser, Yoruba syllabifier, tokenisers | Working |
| `alkebulan-translate` | Translation between African languages and English | Interface |
| `alkebulan-asr` | Automatic speech recognition | Interface |
| `alkebulan-api` | FastAPI REST gateway with OpenAPI docs | Working |

</details>

### Laurette AI

In-progress SaaS for academic writing voice: a Go backend with custom session auth, Next.js 16 + Tailwind 4 front end, and Neon Postgres. Schema, auth and sessions come first; the LLM layer is the next piece.

`Go` · `Next.js 16` · `Tailwind CSS` · `Neon Postgres`

### Nigerian TTS experiments

Local scripts for running YarnGPT2, a WavTokenizer-based speech language model, with its Hausa, Igbo, Yoruba and English speaker prompts. Hands-on time with Nigerian-language speech models alongside the Alkebulan work.

`PyTorch` · `Hugging Face Transformers` · `WavTokenizer`

### CT scan classification with a hand-written CNN

[Public repo →](https://github.com/TheSamclem/CancerDetectionUsingTraditionalCNN)

Loads DICOM CT slices with pydicom, resizes them to 256×256, and trains a plain Keras CNN (L2-regularised conv blocks) on an 80/20 split. 2023.

`Python` · `TensorFlow / Keras` · `pydicom` · `Jupyter`

### Harmful weapon detection

[Public repo →](https://github.com/TheSamclem/Harmful_weapon_detection)

Webcam demo from 2022: OpenCV frames go through a Keras model that returns a bounding box and class probabilities; a "Dangerous" result draws the box and plays an alarm.

`Python` · `OpenCV` · `TensorFlow / Keras`

### AI musical instrument synthesizer

[Public repo →](https://github.com/TheSamclem/Artificial_intelligence_Musical_Instruments_Synthesizer)

Early concept repo from 2022: an AI that analyses recorded sounds, extracts tempo and synthesises several instruments into one track. Outline and README only, no working model.

## stack

| layer | tools |
| :--- | :--- |
| **languages** | `Go` `TypeScript` `JavaScript` `SQL` `Python` |
| **frontend** | `Next.js 15/16` `React 19` `Tailwind CSS` |
| **backend & data** | `Node.js` `Express` `PostgreSQL` `Prisma` `Redis` `RabbitMQ` `Supabase` `Neon` |
| **telephony** | `FreeSWITCH (ESL)` `Asterisk` `IVR` `SMS + OTP` |
| **infra & ops** | `Ubuntu / Debian` `Docker Compose` `nginx` `systemd` `pm2` `Certbot` `Prometheus` `Grafana` |
| **AI & speech** | `PyTorch` `Hugging Face Transformers` `WavTokenizer` `FastAPI` `Jupyter` `NumPy` `pandas` `scikit-learn` |

## activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TheSamclem/TheSamclem/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TheSamclem/TheSamclem/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/TheSamclem/TheSamclem/output/github-contribution-grid-snake.svg" width="100%" />
</picture>

</div>

My contribution graph with a snake in it, regenerated daily by the [workflow](.github/workflows/snake.yml) in this repo.

## contact

Open to senior engineering roles, remote or Lagos. LinkedIn is the fastest way to reach me: [linkedin.com/in/thesamclem](https://linkedin.com/in/thesamclem).

<div align="center">
<br/>
<img src="https://komarev.com/ghpvc/?username=TheSamclem&style=flat-square&color=0ea5e9&label=profile%20views" alt="Profile views"/>
</div>
