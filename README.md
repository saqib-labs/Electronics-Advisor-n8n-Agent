# Second-Hand Electronics Buyer's Checklist & Fair-Price Advisor (n8n)

An automated AI agent built in **n8n** for the Pakistani second-hand electronics market. It evaluates fair market prices in PKR, provides tailored device inspection checklists, routes common FAQs with zero AI tokens, maintains persistent chat memory, and sends a daily HTML shortlist digest via Gmail.

**Author:** Muhammad Saqib  
**Live Hosted Chat Demo:** [Open PK Electronics Advisor](https://muhammadsaqib.app.n8n.cloud/webhook/259f8de9-46b7-48b3-bd31-012fbbeabe4d/chat)

---

## Key Features

- **Zero-Token FAQ Router (`Switch` node):** Uses regex matching to instantly answer greetings (`hi`) and PTA/DIRBS verification queries (`*#06#` → SMS `8484`) without consuming LLM tokens.
- **Resilient Dual-LLM Architecture:** Uses **Google Gemini** as the primary chat model with `Retry On Fail` enabled and **Groq** (`openai/gpt-oss-120b`) as an automatic fallback.
- **Persistent Chat Memory:** Powered by **Supabase** PostgreSQL (`n8n_chat_histories`) to preserve conversation context across sessions.
- **Dynamic Price Reference Database:** Connects to **Google Sheets** (`Electronics_Advisor_DB`) covering **86 models** (Google Pixel smartphones, Dell laptops, HP laptops, and more) and logs shortlisted deals in `Saved_Deals`.
- **Automated Daily Shortlist Digest (Gmail):** Scheduled daily at **9:00 AM PKT** via `Schedule Trigger` inside the merged master workflow. Generates a responsive HTML email featuring:
  - KPI summary cards (`Active Saved`, `Fair / Good`, `High / Avoid`)
  - Quick Overview comparison table with color-coded verdict badges
  - Detailed vertical deal cards with all device fields and a PTA safety checklist
- **Smart Anti-Spam Filtering:** Automatically excludes deals marked **`Purchased`**, **`Bought`**, or **`Skipped`** in the `Status` column, and automatically expires deals older than **7 days** (`MAX_DAYS = 7`). If no active deals remain, no email is sent.
- **Custom Dark-Mode Hosted Chat UI:** Styled with custom CSS featuring a dark-slate gradient header, glowing cyan user bubbles, and mobile-first responsive layout.

---

## Workflow Architecture

Both pipelines live inside a single merged master workflow (**`Electronics_Advisor_Agent.json`**) with independent triggers:

1. **Interactive Chat & AI Pipeline:**
   `When chat message received` → `Switch` (Zero-Token FAQ vs. AI Query) → `AI Agent` (Gemini Primary / Groq Fallback + Supabase Memory + Google Sheets Reference Tools) → Hosted Chat Reply
2. **Automated Daily Digest Pipeline:**
   `Schedule Trigger (9:00 AM)` → `Google Sheets (Saved_Deals)` → `Code (Status & 7-Day Filter + HTML Builder)` → `Gmail (Send HTML Digest)`

---

## How to Import & Run

1. Download **`Electronics_Advisor_Agent.json`** from this repository.
2. In n8n, create a new workflow → click **`⋯` (top right) → Import from File** and select `Electronics_Advisor_Agent.json`.
3. Reconnect your own credentials for:
   - **Google Gemini** (Primary LLM)
   - **Groq** (Fallback LLM)
   - **Supabase / Postgres** (Chat memory)
   - **Google Sheets** (Reference prices & `Saved_Deals`)
   - **Gmail OAuth2** (Daily digest emails)
4. In the `Code` node of the digest flow, adjust `MAX_DAYS` if you want a reminder window other than `7` days.
5. In the **`Gmail`** node, enter your recipient email address.
6. Set the workflow timezone to **`Asia/Karachi`** in **Workflow Settings**.
7. Press **`Ctrl + S`** to save and toggle **Publish / Active** to **ON**.

---

## Tech Stack

- **Automation:** n8n Cloud
- **LLMs:** Google Gemini & Groq (`openai/gpt-oss-120b`)
- **Memory Database:** Supabase (PostgreSQL)
- **Data Store:** Google Sheets (`Electronics_Advisor_DB`)
- **Notifications:** Gmail API (Responsive HTML/Inline CSS)
- **Frontend:** n8n Hosted Chat with custom CSS
