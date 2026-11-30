# 🏦 Portuguese Bank Report Analyst: AI Workflow + Agent (n8n + Gemini)

Turns Portuguese bank results reports (PDF) into clean English KPIs in Google Sheets, then lets you
ask an AI agent questions about the data, e.g. *"Which bank has the strongest CET1 ratio?"*

Built with **n8n**, **Google Gemini** and **Google Sheets**, without writing code.

> 📹 Demo video: _add your LinkedIn post link here_

---

## The problem

Banks publish their quarterly results as long PDF reports, often only in Portuguese. To compare banks,
an analyst has to read every report, find the same figures (profit, capital, loan quality, efficiency),
convert Portuguese number formats, and type everything into a spreadsheet. That has to be done for every bank, every quarter.

Uploading a PDF into a chatbot works for one report, but not for **repeatable, structured, checkable**
data across many banks and periods.

## The solution

The project has two parts:

| Part | Type | What it does |
|---|---|---|
| **1. KPI extractor** | Fixed AI workflow | Reads a report and extracts 10 KPIs into a fixed schema, one row per report |
| **2. Analyst agent** | AI agent | Answers questions about the data, choosing for itself when to read the sheet and when to use the calculator |

I used a fixed workflow where **reliability** matters (the same 10 fields, in the same format, every time) and an
agent only where **flexible reasoning** is needed (answering open questions).

```mermaid
flowchart LR
    A[PDF report<br/>in Google Drive] --> B[Extract text]
    B --> C[Gemini: Information Extractor<br/>JSON schema + rules]
    C --> D[(Google Sheets<br/>bank-kpis)]
    E[Chat question] --> F[AI Agent<br/>Gemini + memory]
    F -- decides to use --> D
    F -- decides to use --> G[Calculator]
    F --> H[Answer in plain English]
```

![Workflow](screenshots/workflow.png)

## What gets extracted

| Field | Portuguese term in reports |
|---|---|
| net_profit (€M) | Resultado líquido |
| total_assets (€M) | Ativo total |
| total_loans (€M) | Crédito / Empréstimos a clientes |
| total_deposits (€M) | Depósitos de clientes |
| npl_ratio (%) | Rácio de NPL (crédito não produtivo) |
| cet1_ratio (%) | Rácio CET1 |
| cost_to_income (%) | Rácio cost-to-income |
| roe (%) | ROE / RoTE (after tax) |

Plus `bank` and `period`.

![Google Sheet output](screenshots/sheet.png)

## The agent

The AI Agent has memory and two tools: **Google Sheets** (read the KPI table) and **Calculator**.
Its instructions require it to:

- read the data before answering and never invent numbers
- use the calculator for any difference or percentage
- say which bank and period each number comes from
- warn when comparing periods of different lengths (e.g. 9 months vs 3 months)

![Agent chat](screenshots/agent-chat.png)

## How I made it reliable

- **Structured output:** a JSON schema forces the same 10 fields every time.
- **Rules for Portuguese formats:** `1.434,5` → 1434.5, `56,9 mil M€` → 56,900 (€M), `21,2%` → 21.2.
- **No guessing:** the model must leave a field empty if it isn't in the text.
- **Checked against the source:** I compared the extracted figures with the original PDFs. In one case the model
  picked a **pre-tax** return ratio instead of the after-tax RoTE. I fixed the field description and re-ran it.
  This showed why AI output needs checking, especially for financial data.

## Data used

Public results press releases (unaudited) from Caixa Geral de Depósitos (1S and 9M 2026),
Millennium bcp (9M 2026) and novobanco (1T 2026), downloaded from each bank's investor relations website.

## How to run it yourself

1. Create an n8n account (cloud trial or free self-hosted Community Edition).
2. Import `Bank_KPI_Extractor.json` (**Workflows → Import from file**).
3. Add your own credentials: a free **Google Gemini API key** (Google AI Studio), **Google Drive** and **Google Sheets**.
4. Create a Google Sheet with these headers in row 1:
   `bank, period, net_profit, total_assets, total_loans, total_deposits, npl_ratio, cet1_ratio, cost_to_income, roe, source_pages`
5. Point the Google Drive and Google Sheets nodes at your own file and sheet.
6. Click **Execute** to extract a report, then **Open chat** to talk to the agent.

## Limitations and next steps

- Run it automatically when a new PDF is added to the Drive folder.
- Store the source page for every number (`source_pages`) for easier auditing.
- Add a scheduled briefing that flags big quarter-on-quarter changes.
- Build a test set of reports with known answers and report an accuracy score.
- This is a learning project, not investment advice.

## Tech

n8n · Google Gemini (Flash) · Google Drive · Google Sheets · JSON Schema · AI Agent with tools and memory
