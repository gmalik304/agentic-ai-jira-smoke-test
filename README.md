# Agentic AI — Jira Bug Analysis + Playwright Smoke Test Automation

A multi-agent demo built with [AutoGen](https://microsoft.github.io/autogen/) that connects a **Jira MCP server** and a **Playwright MCP server** to two LLM agents:

- **BugAnalyst** — pulls the most recent bugs from a Jira project, spots recurring patterns, and designs a manual smoke-test flow.
- **AutomationAnalyst** — takes that flow and executes it live in a browser via Playwright MCP, reporting results (with screenshots) step by step.

The two agents hand off to each other in a `RoundRobinGroupChat` until the automation run reports `TESTING COMPLETE`.

## How it works

1. `BugAnalyst` queries Jira (via [mcp-atlassian](https://github.com/sooperset/mcp-atlassian), run in Docker) for recent bugs in a given project.
2. It synthesizes those bugs into a concrete, step-by-step smoke-test scenario with real URLs and expected outcomes.
3. `AutomationAnalyst` converts that scenario into live browser actions using the [Playwright MCP server](https://github.com/microsoft/playwright-mcp), executing and validating each step.

## Scripts

| File | Jira project | Target app |
|---|---|---|
| `Basics1.py` | `CRED` | `rahulshettyacademy.com/seleniumPractise` (tutorial demo) |
| `Scnario1.py` | `SCRUM` | `uat.xindus.net/xos` |

Both scripts read their configuration from environment variables — set the ones matching the script you're about to run in `.env` before running it.

## Prerequisites

- Python 3.10+
- [Docker](https://www.docker.com/) (runs the Jira MCP server)
- [Node.js](https://nodejs.org/) / `npx` (runs the Playwright MCP server via `@playwright/mcp`)
- An OpenAI API key
- A Jira/Atlassian account with an [API token](https://id.atlassian.com/manage-profile/security/api-tokens)

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy the example env file and fill in your own credentials:

```bash
cp .env.example .env
```

Edit `.env`:

```
OPENAI_API_KEY=your-openai-key
JIRA_URL=https://your-domain.atlassian.net
JIRA_USERNAME=your-email@example.com
JIRA_API_TOKEN=your-jira-api-token
JIRA_PROJECTS_FILTER=YOUR_PROJECT_KEY
```

## Usage

```bash
python Basics1.py
# or
python Scnario1.py
```

The run streams agent output to the console, including the smoke-test plan from `BugAnalyst` and the live Playwright execution log (with screenshots) from `AutomationAnalyst`.

## Notes

- `.env` is git-ignored — never commit real credentials. Use `.env.example` as the template.
- If you rotate your OpenAI or Jira API tokens, just update `.env`; no code changes needed.
