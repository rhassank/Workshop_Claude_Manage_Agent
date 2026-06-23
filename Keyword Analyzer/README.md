# Keyword Analyzer Agent

This folder contains the prompt for a **Claude Managed Agent** that checks whether a given website appears in the first two pages of Google search results for a target keyword.

---

## What's Inside

| File | Description |
|------|-------------|
| `Instructions.txt` | The agent prompt used to build the Keyword Analyzer |

---

## What the Agent Does

When given a **keyword** and a **domain name**, the agent:
1. Searches Google for the keyword
2. Scrapes or inspects the first two pages of results (~20 listings)
3. Reports whether the user's website appears in those results and at what position

---

## How to Run

### Prerequisites

- **Node.js** (v18 or later) — [Download here](https://nodejs.org)
- **Claude Code** installed globally:
  ```bash
  npm install -g @anthropic-ai/claude-code
  ```
- An **Anthropic API key** — get one at [console.anthropic.com](https://console.anthropic.com)
- Set your API key as an environment variable:
  ```bash
  export ANTHROPIC_API_KEY=your_key_here
  ```

---

### Steps

1. **Navigate to this folder** in your terminal:
   ```bash
   cd "Keyword Analyzer"
   ```

2. **Start a Claude Code session:**
   ```bash
   claude
   ```

3. **Copy the contents of `Instructions.txt`** and paste it into Claude Code:
   ```
   I want to create an agent that accepts a keyword and domain name from a user, searches
   Google for that keyword, and checks whether the user's website appears within the first
   two pages of the search results.
   ```

4. **Claude will build the agent.** Once scaffolded, run it and provide your inputs:
   ```
   Keyword: best project management tools
   Domain: mywebsite.com
   ```

5. The agent will search Google and return a result like:
   ```
   ✅ mywebsite.com was found on page 1, position 7 for "best project management tools"
   ```
   or:
   ```
   ❌ mywebsite.com was not found in the first 2 pages of results for "best project management tools"
   ```

---

## Expected Output

- A clear **found / not found** result
- If found: the **page number** and **position** in the search results
- If not found: a confirmation that the domain does not appear in the top ~20 results

---

## Tips

- You can test multiple keywords and domains in the same session — just provide new inputs after each result.
- Google may rate-limit repeated requests. If you hit issues, wait a few seconds between searches or use a search API (e.g., SerpAPI) for higher volume usage.
- Make sure your domain is entered without `https://` or trailing slashes (e.g., `mywebsite.com` not `https://mywebsite.com/`).
