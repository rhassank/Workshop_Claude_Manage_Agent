# Financial Agent

This folder contains two prompts that demonstrate how to use **Claude Code** and **Claude Managed Agents** to automate financial data analysis and reporting.

---

## What's Inside

| File | Description |
|------|-------------|
| `Agent Prompt.txt` | Prompt for a Claude Managed Agent that parses CSV revenue data and generates an executive summary + full-year forecast |
| `Claude Code Prompt.txt` | Prompt for Claude Code to merge two Excel files, clean the data, convert currencies, and build an HTML dashboard |
| `Acme_Holdings_Financials_2024_2025.xlsx` | Financial data for Acme Holdings |
| `NorthStar_Industries_FY2025.xlsx` | Financial data for NorthStar Industries |
| `csv data.csv` | Raw CSV revenue data for the agent to analyze |
| `Merged_Financial_Report.xlsx` | Expected output — merged and cleaned Excel file |
| `Revenue_Dashboard.html` | Expected output — interactive HTML revenue dashboard |

---

## Prompt 1 — Revenue Analysis Agent (Claude Managed Agent)

This prompt builds an agent that reads CSV revenue data and produces an executive summary and full-year revenue forecast.

### Steps

1. **Install Claude Code**
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. **Open your terminal** and navigate to this folder:
   ```bash
   cd "Financial Agent"
   ```

3. **Start a Claude Code session:**
   ```bash
   claude
   ```

4. **Copy the contents of `Agent Prompt.txt`** and paste it into the Claude Code prompt:
   ```
   Create an agent that can parse my CSV data and generate an executive summary of my
   revenue performance. The agent should also forecast the projected revenue for the full
   year based on the available data.

   If the user asks anything outside this scope, politely respond that the agent can only
   process financial data and generate executive summaries.
   ```

5. **Claude will scaffold the agent.** Once it's ready, point it to `csv data.csv` and ask:
   ```
   Analyze csv data.csv and give me an executive summary with a full-year revenue forecast.
   ```

### Expected Output

- A written executive summary of revenue performance (trends, top periods, anomalies)
- A projected full-year revenue figure based on the available data
- The agent politely declines any requests outside financial analysis

---

## Prompt 2 — Excel Merge & Dashboard (Claude Code)

This prompt uses Claude Code directly to merge two Excel files, clean and normalize the data, convert currencies, and build an HTML management dashboard.

### Steps

1. **Install Claude Code** (if not already done):
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. **Open your terminal** and navigate to this folder:
   ```bash
   cd "Financial Agent"
   ```

3. **Start a Claude Code session:**
   ```bash
   claude
   ```

4. **Copy the contents of `Claude Code Prompt.txt`** and paste it into Claude Code:
   ```
   Merge both XLS files and make sure all the data is cleaned, accurate, and properly formatted.

   If the files use different currencies, find the latest exchange rates from the internet
   and convert the values consistently.

   Then create a simple HTML dashboard for management that allows them to compare the
   revenue of both companies.
   ```

5. **Claude Code will:**
   - Read `Acme_Holdings_Financials_2024_2025.xlsx` and `NorthStar_Industries_FY2025.xlsx`
   - Fetch live exchange rates if currencies differ
   - Produce a merged and cleaned `Merged_Financial_Report.xlsx`
   - Generate `Revenue_Dashboard.html`

6. **Open the dashboard** by double-clicking `Revenue_Dashboard.html` in your browser.

### Expected Output

- `Merged_Financial_Report.xlsx` — a single, clean Excel file combining both companies' data with consistent currency
- `Revenue_Dashboard.html` — an interactive management dashboard with side-by-side revenue comparisons

---

## Tips

- Make sure your Anthropic API key is set before running Claude Code:
  ```bash
  export ANTHROPIC_API_KEY=your_key_here
  ```
- Claude Code works best when the data files are in the same directory as your working session.
- The HTML dashboard opens directly in any modern browser — no server needed.
