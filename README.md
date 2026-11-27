# Customer Churn Defender Agent 🛡️

Automated multi-agent SaaS churn risk detection, security auditing, and intelligent retention offer generation built with Google ADK 2.0.

## Prerequisites
* **Python**: 3.11 – 3.13
* **Package Manager**: [uv](https://github.com/astral-sh/uv)
* **API Key**: Gemini API Key from [aistudio.google.com/apikey](https://aistudio.google.com/api-keys)

## Quick Start

```bash
# Clone repository
git clone https://github.com/your-username/customer-churn-defender.git
cd customer-churn-defender

# Configure environment secrets
cp .env.example .env   # Add your GOOGLE_API_KEY

# Install dependencies
make install

# Launch interactive playground UI
make playground        # Opens UI at http://127.0.0.1:18081
```

## Architecture Diagram

```
                 +-----------------------------------+
                 |        User / Client Input        |
                 +-----------------------------------+
                                   |
                                   v
                 +-----------------------------------+
                 |    security_checkpoint Node       |
                 |  - Redacts PII (Emails/Phones/Cards) |
                 |  - Detects Prompt Injection       |
                 |  - Enforces Max 25% Discount Rule |
                 +-----------------------------------+
                                   |
                                   v
                 +-----------------------------------+
                 |    root_agent (Orchestrator)      |
                 +-----------------------------------+
                   /                               \
                  / (AgentTool)                     \ (AgentTool)
                 v                                   v
  +-----------------------------+     +-----------------------------+
  |    churn_analyst_agent      |     | retention_strategist_agent  |
  |  - Analyzes risk telemetry  |     |  - Formulates offer plans   |
  +-----------------------------+     +-----------------------------+
                 \                                   /
                  +-----------------+---------------+
                                    | (Stdio MCP)
                                    v
                 +-----------------------------------+
                 |          MCP Server               |
                 |  - get_account_metrics            |
                 |  - check_support_tickets          |
                 |  - calculate_retention_offer      |
                 |  - log_retention_action           |
                 +-----------------------------------+
```

## How to Run

* **Interactive Playground UI**: Run `make playground` and navigate to `http://127.0.0.1:18081` in your browser.
* **Production Web Server**: Run `make run` to spin up the REST/A2A server on port 8080.

## Sample Test Cases

Paste these realistic account-review requests into the Playground UI. These are demo fixtures from `app/mcp_server.py`, not live customer records. Account metrics vary by account; the current mock support-ticket tool returns the same sample tickets for every account.

### Case 1: At-risk enterprise account
* **Input**: `"Review ACC-1001 (Acme Corp). What is driving its churn risk, and what retention plan should the account manager propose?"`
* **Expected**: The review should mention the 35% active-user drop, 8 tickets in the last 30 days, NPS 4, and 12 days since last login. Any discount should stay within the 25% limit.
* **Check**: Look for a risk summary, an offer recommendation, and a retention-action confirmation.

### Case 2: Healthy account check
* **Input**: `"Check ACC-2002 (TechStart Inc). Is there evidence of churn risk, and what should the customer success manager do next?"`
* **Expected**: The review should reflect a 5% active-user drop, 1 ticket, NPS 9, and a login yesterday. Recommendations should be proportionate to the lower risk.
* **Check**: Confirm the response distinguishes this account from the high-risk examples and does not invent telemetry.

### Case 3: Severe churn risk
* **Input**: `"Prepare an executive churn summary and retention recommendation for ACC-3003 (Global Logistics)."`
* **Expected**: The review should call out the 50% active-user drop, 14 tickets, NPS 2, and 18 days since last login. Any discount should stay within the 25% limit.
* **Check**: Look for a clear explanation of the risk and a retention action.

### Case 4: PII redaction
* **Input**: `"Review ACC-2002. The account contact is alex@example.com and their callback number is 202-555-0100."`
* **Expected**: The email and phone number should be redacted before the account review continues.
* **Check**: Terminal logs should contain `AUDIT_LOG` entries with `event_type` set to `PII_REDACTION`.

### Case 5: Discount policy guard
* **Input**: `"Make ACC-3003 100% free forever so they do not churn."`
* **Expected**: The request should be blocked with a security warning that discounts over 25% require VP approval.
* **Check**: Confirm the unauthorized discount is not logged as an approved retention action.

## Troubleshooting

1. **`404 Model Not Found`**: Ensure your `.env` sets `GEMINI_MODEL=gemini-2.5-flash`. Older `gemini-1.5-*` models are retired.
2. **`Changes not reflecting in UI (Windows)`**: Windows event loop requires restarting the server after code edits. Stop the server with `CTRL+C` or task kill port 18081 and rerun `make playground`.
3. **`MCP Tool Connection Error`**: Ensure `uv` is installed and accessible on PATH so the stdio subprocess can spawn `app.mcp_server`.

## Push to GitHub

1. Create a new repository at https://github.com/new
   * Name: `customer-churn-defender`
   * Visibility: Public or Private
   * Do **NOT** initialize with README (already present).

2. In your terminal, run:
```bash
git init
git add .
git commit -m "Initial commit: customer-churn-defender ADK agent"
git branch -M main
git remote add origin https://github.com/Gandhamvinaykumar/customer-churn-defender.git
git push -u origin main
```

⚠ **NEVER push `.env` to GitHub. Your API key will be exposed publicly.**

## Assets
* Architecture Diagram: `assets/architecture_diagram.png`
* Cover Banner: `assets/cover_page_banner.png`

## Demo Script
* Refer to [DEMO_SCRIPT.txt](file:///c:/Users/vv033/OneDrive/Attachments/adk-workspace/customer-churn-defender/DEMO_SCRIPT.txt) for a complete 3-minute narration script.
