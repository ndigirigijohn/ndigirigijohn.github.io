# About John Ndigirigi

> Product Engineer, Full-stack & AI. John Ndigirigi is a product engineer (full-stack and AI) based in Nairobi, Kenya, working remotely with startups, product teams and agencies worldwide, mainly in the UK, Europe and North America. He builds and ships AI features and complete products, with product thinking, security and operations included, and sells fixed-price packages: AI Discovery Sessions, AI Feature Reviews, AI Feature Pilots, AI Feature Sprints, Product Builds, fractional engineering and team workshops. He also works white-label for agencies and through Toptal.

## Experience

### Product Engineer, Full-stack & AI, Independent

Dec 2025 – Present · Remote

My own practice: fixed-price AI and product engineering for startups, product teams and agencies, directly or through Toptal.

- Accepted into Toptal's freelance network in June 2026 after its multi-stage technical screening.
- Mobile Lead on a children's digital wellness app (US Toptal client), Jul – Aug 2026: led mobile development in an 8-person team spanning backend, QA, DevOps and mobile, delivering separate iOS and Android experiences for parents, children and coaches in Expo React Native and TypeScript.
- Built secure sign-in (one-time passcodes, Sign in with Apple, Sign in with Google) and in-app subscriptions with RevenueCat, gating paid features by entitlement.
- Established the release pipeline: automated linting, type checks, tests and builds, with submission to TestFlight and Google Play through GitHub Actions and EAS.

### Founder & Lead Engineer, QuoteKamili

Sep 2026 – Present · Remote

B2B SaaS for trade and industrial suppliers in the UK, Ireland and the US, from electrical, plumbing and HVAC to industrial and MRO, hardware, building materials and metals, turning requests for quotes into complete, priced quotes.

- Built an AI pipeline that reads quote requests in any format (emails, PDFs, faxes, scans, spreadsheets, photos of handwritten lists, bills of quantities), matches each line to the supplier's catalogue and returns a complete quote in under a minute instead of hours of retyping.
- Run an evaluation suite with accuracy gates on every change: every line item captured, 98% field accuracy and the correct source cited for 97% of lines in internal evaluation.
- The AI only reads the request. Prices, fees, totals and unit conversions run in tested code from the supplier's own price lists and fee rules, and supplier pricing is never sent to a model. Every quote line links to its place in the source document, and a rep approves each quote before it goes to a customer or the ERP.
- Architected a multi-tenant platform on AWS (ECS Fargate, RDS PostgreSQL with pgvector, CDK) with row-level security in the database and idempotent background jobs, so retries never create duplicate quotes or charges.
- Test pricing and credit rules with property-based tests (fast-check) and run UI tests in real Chromium, WebKit and Firefox with Vitest, Playwright and axe-core, and ship one React codebase to web, iOS and Android (Capacitor) and desktop (Tauri).

### Lead Developer, Sociale

Sep 2025 – May 2026 · Remote

Multi-tenant platform for savings groups and credit unions across Africa (SACCOs, chamas, stokvels and ROSCAs).

- Led a team and architected the platform: a Node.js REST API on PostgreSQL with row-level security, giving every cooperative fully isolated data without per-tenant infrastructure, plus a React admin dashboard and a React Native member app.
- Integrated an AI credit-scoring engine and built LLM agents for board reporting, risk analysis and a multilingual member assistant, all running in production financial software.
- Built portable Financial Passports that turn a member's verified contribution and repayment history into credentials they can take between institutions, and an on-chain cooperative treasury with multi-signature withdrawals.

### Identity Solutions Engineer, DIGN

Dec 2025 – May 2026 · US (Remote, contract, part-time)

- Built integration and demo sites for enterprise partners on a KERI-based identity platform, covering supply chain provenance and onboarding scenarios against live AWS-hosted agents.
- Wrote the partner integration documentation and researched interoperability with the vLEI and GLEIF ecosystem.

### Lead Developer & Maintainer, Notamperdata

Mar 2024 – Feb 2026 · Remote (part-time) · Open source

- Built and maintained an open-source Google Workspace add-on, published on the Workspace Marketplace, with a Next.js verification app that gives research data a tamper-evident audit trail.
- Designed for privacy: only SHA-256 hashes leave Google's infrastructure, anchored on the Cardano blockchain.

### Software Engineer, Blocktrust

Mar 2024 – Sep 2025 · Germany (Remote)

- Built a no-code workflow platform in C# and .NET that lets organisations compose credential issuance, KYC verification and sign-in flows without writing code.
- Delivered a fully client-side credential builder and an endorsement system whose credentials expire automatically, so stale endorsements can't be misused.

### Software Engineer, DirectEd Development Foundation

Dec 2022 – Mar 2024 · UK (Remote)

- Built full-stack MERN (MongoDB, Express, React, Node.js) applications, the core of DirectEd's platform work, and maintained the Python FastAPI back end on AWS that powered the main platform API.
- Built internal tools, including a student onboarding platform based on self-sovereign identity.
- Guided interns as they implemented several client projects, from design through delivery.
- Joined as a tutor and intern before moving into engineering contracts.

### Web Developer, Freelance

2021 – Nov 2022 · Remote

- Delivered web applications, automation scripts and fixes for clients in React, Node.js and Python.

## Contact

- Book a 30-minute intro call: https://cal.com/ndigirigijohn/30min
- Email: johnndigirigi01@gmail.com
- LinkedIn: https://www.linkedin.com/in/ndigirigijohn/
- GitHub: https://github.com/ndigirigijohn
- X: https://x.com/ndigirigi__john
- Location and hours: Nairobi, UTC+3 · Clients worldwide · Full overlap with UK and European hours, 4+ hours with the US