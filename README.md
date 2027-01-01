# FinPilot

A personal finance decision-support app. It shows where your money goes, what is due next and how spending affects your goals. It does not give investment or financial advice.

Built for the Agentic AI Hackathon '27 by Product Space (Problem Statement 2).

## Features
- Upload CSV, Excel or PDF statements and bill photos
- Automatic categories that you can correct
- Recurring payments, subscriptions and upcoming obligations
- Unusual spending, duplicate charges and subscription price rises
- Monthly income and expense summary, budgets and savings goals
- "Can I afford this?" check
- Questions in plain English and a downloadable monthly report

## How it works
- Totals, recurring payments, alerts and goals are calculated by rules in JavaScript.
- AI (Google Gemini) reads PDFs and bill images, sorts unclear merchants, answers open questions and writes summaries.
- Four common questions are answered without AI.

Everything is in `index.html`. There is no server or build step. Libraries (SheetJS, PDF.js) and fonts load from public CDNs, so it needs an internet connection.

## Run it
Open `index.html` in a modern browser, or host it with GitHub Pages: Settings, Pages, Deploy from a branch, `main`, `/ (root)`.

## Turn on AI
1. Create an API key at https://aistudio.google.com/apikey
2. Click **Connect AI** in the app and paste the key.

The key is stored only in your browser. Never commit a key to this repository.

## Try it
The app opens with sample data. To test uploads, use the made-up files in `sample-data/`.

## Privacy and limitations
- Records are saved in your browser and do not sync between devices.
- AI requests send financial data to Google. Use sample or masked data.
- Recurring payments are detected from roughly monthly patterns and need at least two months of data.
- AI can misread documents, so check imported records.
- Single user, no login.
