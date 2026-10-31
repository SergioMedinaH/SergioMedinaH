# Hi, I'm Sergio Medina

**AI Engineer & Full-Stack Developer.** Final-year Data Science & AI student at Universidad Politécnica de Madrid (UPM), on a full-year exchange at KTH Royal Institute of Technology in Stockholm until June 2027.

I build products from scratch, end to end: real-time voice AI, mobile apps, backends and the infrastructure behind them.

[CV (PDF)](https://cv.sergio-medina.com/Sergio-Medina-CV.pdf) · [Portfolio](https://cv.sergio-medina.com) · [LinkedIn](https://www.linkedin.com/in/sergiomedinah/) · [sergiomher@gmail.com](mailto:sergiomher@gmail.com)

## What I'm building

**[Talq AI](https://apps.apple.com/app/id6759484419)**: real-time voice AI app for practicing spoken languages. Live on the App Store, built solo.
- Voice pipeline: Deepgram speech-to-text, Silero VAD, gpt-oss-120b on Groq with automatic fallback to gpt-oss-20b, and Inworld text-to-speech, on a self-hosted LiveKit / WebRTC server (VPS, Docker).
- Cut billed speech-to-text audio by ~33% by gating it with voice activity detection, and LLM cost per conversation by ~65%.
- Personalized recommender: OpenAI embeddings and pgvector search, re-ranked with behavioral, freshness and diversity (MMR) signals in background jobs (Redis, BullMQ).
- React Native / Expo, Node.js, Supabase, RevenueCat, Sentry, PostHog.

**[Consta](https://heyconsta.app)**: social accountability app where friends validate your goals with in-app proof. Launching on iOS and Android, built solo.
- React Native / Expo with native tabs, widgets and Live Activities, plus Swift and Kotlin native modules.
- Supabase backend secured in the database: row-level security, security-definer RPCs, rate limiting and automatic moderation (OpenAI moderation API, Deno edge functions).
- 60+ versioned migrations, 40 SQL tests and CI/CD with GitHub Actions; 170+ commits in 6 weeks.

**AI outreach system**: automated lead research, LLM-personalized messages and sending at scale. Generated €20,000+ in sales pipeline for a client in under 30 days.

**[Vigil AI](https://github.com/SergioMedinaH/best-hackathon-2026)**: JetBrains IDE plugin that finds vulnerabilities with Semgrep and uses LLM agents to validate, explain and fix them. Built in a team of four at BEST UC3M Hackathon 2026.

## What I'm looking for

- **Part-time** roles in Stockholm, from November 2026.
- **Internships or graduate roles** from June 2027 in AI/ML, data or full-stack engineering. Stockholm, Spain or elsewhere in Europe; open to relocation.

## Tech

- **AI and data:** Python, PyTorch, scikit-learn, pandas, NumPy, SQL, LLMs (OpenAI, Groq, OpenRouter), AI agents, embeddings and semantic search (pgvector), recommender systems, speech-to-text
- **Full-stack:** TypeScript, Java, React, Next.js, React Native / Expo, Node.js / Express, REST APIs, Swift and Kotlin native modules
- **Infrastructure:** PostgreSQL / Supabase, Redis / BullMQ, Docker, LiveKit / WebRTC, GitHub Actions (CI/CD), Vercel, Google Cloud, Sentry, PostHog

Talq AI and Consta are closed source. Happy to walk through the architecture in an interview.
