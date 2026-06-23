# Claude Managed Agents — Workshop 1

A hands-on collection of prompts and examples demonstrating how to use **Claude Code** and **Claude Managed Agents** to automate real-world tasks: financial analysis, data merging, dashboard generation, and SEO keyword tracking.

> 📊 The workshop presentation (`Claude-Managed-Agents-Beginner.pptx`) was also generated using Claude.

---

## What Is This?

This repository is a beginner-friendly workshop showing how to go from a plain-English prompt to a fully working AI agent — no boilerplate, no complex frameworks. You write the intent; Claude handles the implementation.

Each folder is a self-contained example with its own prompt, sample data, and expected outputs.

---

## Prerequisites

Before running any example, make sure you have:

1. **Node.js** (v18 or later) — [Download here](https://nodejs.org)
2. **Claude Code** installed globally:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```
3. An **Anthropic API key** — get one at [console.anthropic.com](https://console.anthropic.com)
4. Set your API key:
   ```bash
   export ANTHROPIC_API_KEY=your_key_here
   ```

---

## Folder Structure

```
Workshop 1/
│
├── README.md                              ← You are here
├── Claude-Managed-Agents-Beginner.pptx   ← Workshop slides (generated with Claude)
│
├── Financial Agent/
│   ├── README.md                          ← Step-by-step instructions
│   ├── Agent Prompt.txt                   ← Revenue analysis agent prompt
│   ├── Claude Code Prompt.txt             ← Excel merge + dashboard prompt
│   ├── csv data.csv                       ← Sample revenue data
│   ├── Acme_Holdings_Financials_2024_2025.xlsx
│   ├── NorthStar_Industries_FY2025.xlsx
│   ├── Merged_Financial_Report.xlsx       ← Expected output
│   └── Revenue_Dashboard.html             ← Expected output
│
└── Keyword Analyzer/
    ├── README.md                          ← Step-by-step instructions
    └── Instructions.txt                   ← Keyword ranking agent prompt
```

---

## Examples

### 1. Financial Agent

**Location:** `Financial Agent/`

Two prompts that show different Claude capabilities:

| Prompt | What It Does |
|--------|-------------|
| `Agent Prompt.txt` | Builds a Claude Managed Agent that reads CSV revenue data and produces an executive summary with a full-year forecast |
| `Claude Code Prompt.txt` | Uses Claude Code to merge two Excel files, normalize currencies using live exchange rates, and generate an HTML dashboard |

**Expected outputs:**
- A written executive summary and revenue forecast
- `Merged_Financial_Report.xlsx` — clean, combined financial data
- `Revenue_Dashboard.html` — interactive browser dashboard comparing both companies

See [`Financial Agent/README.md`](Financial%20Agent/README.md) for full step-by-step instructions.

---

### 2. Keyword Analyzer

**Location:** `Keyword Analyzer/`

A Claude Managed Agent that accepts a keyword and a domain name, searches Google, and reports whether the site appears in the first two pages of results.

**Expected output:**
- A found/not-found result with page number and position (if found)

See [`Keyword Analyzer/README.md`](Keyword%20Analyzer/README.md) for full step-by-step instructions.

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name/Workshop\ 1

# 2. Set your API key
export ANTHROPIC_API_KEY=your_key_here

# 3. Start Claude Code in any example folder
cd "Financial Agent"
claude
```

Then paste the contents of the relevant prompt file and follow the instructions in that folder's README.

---

## How Claude Managed Agents Work

```
Your prompt (plain English)
        ↓
   Claude Code
        ↓
  Builds the agent  ←→  Tools (file I/O, web search, APIs)
        ↓
  Expected output (report / dashboard / analysis)
```

1. You describe what you want in natural language.
2. Claude Code scaffolds a working agent with the right tools.
3. The agent executes the task and produces the output.

---

## Workshop Slides

The presentation `Claude-Managed-Agents-Beginner.pptx` walks through the concepts behind Claude Managed Agents — what they are, how they differ from simple prompts, and how to structure agent instructions effectively.

> **The presentation itself was generated using Claude**, demonstrating that Claude can be used not just to build agents, but also to create supporting materials like slide decks and reports.

---

## Resources

- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic API reference](https://docs.anthropic.com/en/api)
- [Claude Managed Agents overview](https://docs.anthropic.com/en/docs/agents)
- [Anthropic Console](https://console.anthropic.com)
