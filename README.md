![Crimson AF monogram in the sun over Red Rock Canyon](./assets/red-rock-af.png)

# Avery Fernandez

**Software Engineer · Rust, Cloud & Applied AI**

I build desktop applications in Rust and the cloud services behind them. I’m based in Las Vegas and open to local roles or remote work from Nevada.

[Projects](#selected-projects) · [Portfolio](https://optimumaf.com/) · [Résumé](https://optimumaf.com/Avery_Fernandez_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/avery-fernandez/) · [Email](mailto:avery@optimumaf.com)

## Experience

### F4 Industries (YC S25)

**Founding Engineer** · Sep 2025 – Dec 2026

As F4’s first founding engineer, I led development of a Windows app for reviewing manufacturing drawings. I owned cloud architecture and deployment decisions.

- Built F4’s Google Cloud infrastructure with Terraform, separating environments and isolating tenant data across Cloud Run and Firestore.
- Developed markup and reporting tools for PDF and CAD drawings in Rust and Dioxus. Integrated OpenCV and ONNX Runtime to segment drawings and recognize symbols.
- Reorganized the Rust monorepo so the Windows app and cloud services shared types. Maintained CI checks that kept document parsing separate from export logic.
- Cut backend upload time from **423 to 144 seconds (66%)** in a 204-PDF benchmark by reusing file bytes and precomputed metadata. File hashes, sizes, and page counts matched the originals.
- Ran the website’s CI/CD pipeline and production deployments. Verified which release served live traffic and kept the previous version ready for rollback.
- Automated Windows installer signing, in-app updates, and smoke tests with GitHub Actions and Cloud Build.

### Pariveda

**Consultant** · Jun 2025 – Sep 2025

I worked one-on-one with client decision-makers and led meetings to define software requirements. A client later came directly to me for follow-up engineering work.

- Built websites and backend services on AWS, designed and consolidated databases, and developed APIs.
- Refined customer-facing screens in React and TypeScript, built an admin panel for managing organizations and users, and integrated Stripe subscriptions and licensing.

### University of Alabama Libraries

**Team Lead, Software Engineer** · Part-time · Oct 2021 – May 2025

As a student, I led software development for **20+ faculty research projects**. For one professor studying thousands of papers, I automated batch downloads, text extraction, analysis, and visualization.

- Built a Python tool that found related books across **2.4 million catalog records in under 15 seconds**.
- Created a dashboard that charted publication trends by journal, year, and country using up to **10,000 PubMed records per query**.
- Built a FastAPI service with llama.cpp so researchers could run language models locally. Deployed a separate retrieval-augmented chatbot on the library’s development site.
- Led **70+ technical workshops** and wrote **20+ scholarly API examples**. I coauthored this [Python tutorial on the Scopus API](https://ua-libraries-research-data-services.github.io/UALIB_ScholarlyAPI_Cookbook/python/scopus.html).

## Selected projects

[**LocalLore**](https://github.com/OptimumAF/LocalLore) · [Case study](https://optimumaf.com/projects/locallore/) · [Steam page](https://store.steampowered.com/app/5780070/LocalLore/)<br>I lead development of a Windows story game where characters remember what they witnessed. The Rust engine saves each move before generating dialogue locally with llama.cpp. If a reply fails, retrying it won’t repeat the move.

[**WhatShouldIPlay**](https://github.com/OptimumAF/WhatShouldIPlay) · [Try it live](https://optimumaf.github.io/WhatShouldIPlay/)<br>Choose a game by genre, play mode, and time available. I built the React and TypeScript web app, a Rust desktop client that finds installed games, and a catalog refresh job that can switch sources if a feed fails.

[**Circadian Predictive Coding**](https://github.com/OptimumAF/Circadian-Predictive-Coding) · [Experiment](https://optimumaf.com/projects/circadian-predictive-coding/)<br>Can a model learn a revised workflow without forgetting the original? I tested alternating wake and sleep cycles in NumPy and PyTorch. A dashboard shows which tasks each model retains, loses, or relearns.

[**PoE 2 Campaign Overlay**](https://github.com/OptimumAF/poe2-campaign-overlay) · [Release](https://github.com/OptimumAF/poe2-campaign-overlay/releases/latest)<br>I built a Windows overlay in Rust that reads the game log to track campaign progress. Stable objective IDs let players update the guide without losing their checkmarks.

### Web and Android apps

- [**Latter Day Learning**](https://latter-day-learning-scripture-study.pages.dev/) — Study offline and sync later. The app saves progress and queues each update in one IndexedDB transaction. The server counts retried updates only once. [Sync design](https://optimumaf.com/projects/latter-day-learning/)
- [**MyRecipes**](https://optimumaf.com/projects/myrecipes/) — A Flutter cookbook that turns recipe photos into editable drafts. I fixed a bug where TalkBack read “¼ cup” as “four cups” and verified the correction on Android.
- [**BoredBundle**](https://optimumaf.com/apps/#boredbundle) — Switch between 32 offline games and pick up each one where you left off. I wrote a SQLite test to verify that all 32 saves survive a process restart.
- [**Cards Companion**](https://optimumaf.com/apps/#cards-companion) — Correct an earlier hand and the scorekeeper recalculates later totals, including carryover penalties in Spades.

[Browse all projects](https://optimumaf.com/projects/)

**First place, PNC Fintech Challenge (2024)** — I co-built a Flask and SQL budgeting assistant using OpenAI.
