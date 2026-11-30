# PR Review Agent

An AI-powered Pull Request review agent built using the **Claude Agent SDK**.

## Overview

The agent automates code reviews by coordinating multiple specialized AI reviewer agents. It analyzes pull requests, identifies potential issues, checks code quality, and consolidates findings into a single review comment.

### Key Features

- **Multi-Agent Reviews:** Uses specialized subagents to review different aspects of code.
- **MCP Tools:** Provides custom tools for fetching PR metadata, checking Python docstrings, and posting review comments.
- **Hooks:** Implements safety checks, evidence validation, and logging.
- **Persistent Sessions:** Remembers previous review sessions and resumes conversations for the same PR.
- **Session Forking:** Supports creating independent review sessions without modifying the original conversation.
- **Project Instructions:** Uses `CLAUDE.md` to enforce consistent review guidelines.

## Tech Stack

- Python
- Claude Agent SDK
- MCP (Model Context Protocol)
- Claude AI
- AsyncIO

## Project Structure

| File | Purpose |
|---|---|
| `agent.py` | Main entry point; orchestrates the review process |
| `subagents.py` | Defines specialized review agents |
| `tools.py` | Implements custom MCP tools |
| `hooks.py` | Handles safety checks and lifecycle hooks |
| `session_index.py` | Manages PR-to-session mappings |
| `context_check.py` | Handles context-related checks |
| `CLAUDE.md` | Defines project-level review instructions |
| `snippets.md` | Reference snippets and implementation notes |

## Setup & Installation

**1. Clone the repository**

```bash
git clone https://github.com/Nikki021/PR-Review-Agent.git
cd PR-Review-Agent
```

**2. Create a virtual environment**

```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

**3. Install the Claude Agent SDK**

```bash
pip install claude-agent-sdk
```

**4. Configure authentication**

Set up your Anthropic API credentials using the authentication method supported by the Claude Agent SDK.

For API-key authentication:

```bash
export ANTHROPIC_API_KEY="your-api-key"
```

On Windows PowerShell:

```powershell
$env:ANTHROPIC_API_KEY="your-api-key"
```

## Running the Project

Make sure you run the application from inside the project directory.

**Run a review for a specific PR:**

```bash
python agent.py 143
```

**Run with a custom instruction:**

```bash
python agent.py 142 "Review this PR focusing on security and performance."
```

If no PR number is provided, the application defaults to PR #143.

## How It Works

1. The agent receives a PR number and initializes or resumes its session.
2. Claude analyzes the repository and retrieves PR metadata using custom MCP tools.
3. Specialized reviewer subagents independently analyze the changes.
4. Hooks enforce safety checks and ensure findings are supported by evidence.
5. The agent consolidates the findings into a single review comment.
6. The session ID is saved so future reviews can resume the conversation.

---

**Note:** This repository currently uses mock PR metadata and a simulated review-comment tool for demonstration purposes. It is not yet connected to the live GitHub API.
