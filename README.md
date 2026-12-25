# SpendSpark

**A desktop-oriented expense and subscription tracking prototype with visual spending insights.**

SpendSpark combines a Next.js frontend with an Electron desktop window. It demonstrates a personal finance dashboard, expense and subscription views, reports, and a Gemini-powered insight generator.

[![Next.js](https://img.shields.io/badge/Next.js-15.5.9-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Electron](https://img.shields.io/badge/Electron-42-47848F?logo=electron&logoColor=white)](https://www.electronjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## Features in the current repository

| Area | What it demonstrates |
| --- | --- |
| Dashboard | Spending totals, recent transactions, subscription counts and upcoming renewal indicators |
| Expenses | Transaction table, categories, and add/edit/delete interface controls |
| Subscriptions | Recurring cost, billing cycle and next-renewal cards |
| Reports | Category breakdowns and spending trend charts using Recharts |
| AI insights | Genkit flow using Gemini 2.5 Flash to summarize sample spending and subscription data |
| Desktop | Electron window and Windows NSIS packaging configuration |

**Project status:** prototype. The dashboard, subscription and report views use seeded example data. Expense management controls and persistent data storage are not yet fully wired. Firebase is listed as a dependency, but the inspected code does not implement Firebase authentication or synchronization.

## Architecture

~~~mermaid
flowchart LR
  E[Electron window] --> N[Next.js application]
  N --> D[Dashboard and reports]
  N --> S[Sample expense and subscription data]
  N --> A[Genkit server flow]
  A --> G[Google Gemini API]
~~~

## Technology stack

- Next.js 15.5.9, React 19 and TypeScript
- Electron, electron-builder and NSIS packaging
- Tailwind CSS, Radix UI / shadcn-style components, Lucide
- Recharts for visualizations
- Genkit and Google GenAI for the optional insight flow

## Getting started

Use a current Node.js LTS (Node 22 or 24 recommended), npm and Git. For the intended Windows installer, use an appropriate Windows build environment.

~~~bash
git clone https://github.com/om-3/SpendSpark.git
cd SpendSpark
npm install
~~~

Create a local `.env.local` in the repository root for the AI flow:

~~~dotenv
GOOGLE_GENAI_API_KEY=your_key_here
~~~

Obtain a key from [Google AI Studio](https://aistudio.google.com/). Keep it out of version control. The server flow reads `GOOGLE_GENAI_API_KEY`; the onboarding form stores `GEMINI_API_KEY` in browser local storage and does not automatically supply the server environment variable. Configure the server variable separately.

Run the application:

~~~bash
npm run dev
~~~

This starts Next.js on port 3000, waits for it to become available, and launches Electron. For browser-only development:

~~~bash
npm run next-dev
~~~

Open http://localhost:3000.

## Build and packaging

~~~bash
npm run build
npm run dist
~~~

`npm run dist` runs the Next.js build and electron-builder; artifacts are configured to go into `dist/` with a Windows NSIS installer target. The current packaged Electron entry point expects `out/index.html`, while Next.js is configured for standalone output and the builder includes `.next/`. Align these paths and verify packaged startup before distributing an installer.

## Project structure

~~~text
electron/main.js                        Electron main process
src/app/page.tsx                        Onboarding
src/app/(dashboard)/dashboard/          Overview and renewals
src/app/(dashboard)/expenses/           Expense interface
src/app/(dashboard)/subscriptions/      Subscription interface
src/app/(dashboard)/reports/            Spending charts
src/components/ai-insights-panel.tsx    AI insight interface
src/ai/                                 Genkit configuration and flows
package.json                            Development and packaging scripts
next.config.ts                          Next.js configuration
~~~

## Roadmap

- Wire up expense and subscription CRUD, validation and durable storage.
- Calculate renewal alerts from actual billing dates.
- Connect reports and AI insights to user-approved data instead of samples.
- Move API key management to a safer server/desktop configuration.
- Fix production packaging and verify installer launches.
- Add automated tests and backup/export functionality.

The prototype does not connect to bank accounts; generated insights are illustrative.

## License

No repository-wide license file is currently present. Contact the maintainer about reuse or contributions.

**Om Yerpude** · [GitHub](https://github.com/om-3) · [LinkedIn](https://www.linkedin.com/in/om-yerpude-dev)
