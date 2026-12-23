# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2026-12-23 13:26 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.8** | 160.2k | 🚀 +741 | 138 | today | `orchestration` |
| 2 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **84.7** | 124.2k | 🚀 +507 | 77 | 14 days ago | `web-agent` |
| 3 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **80.3** | 46.7k | 🚀 +302 | 104 | today | `orchestration` |
| 4 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **79.3** | 31.5k | 🚀 +204 | 371 | 1 day ago | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **78.0** | 62.2k | 🚀 +215 | 177 | 4 days ago | `multi-agent` |
| 6 | [Google ADK](https://github.com/google/adk-python) | 🟢 **75.9** | 22.8k | 🚀 +115 | 331 | 5 days ago | `orchestration` |
| 7 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **73.8** | 30.4k | 🚀 +123 | 2411 | 5 days ago | `typescript` |
| 8 | [Haystack](https://github.com/deepset-ai/haystack) | 🟢 **71.2** | 27.3k | 📈 +62 | 229 | 12 days ago | `pipeline` |
| 9 | [Agno](https://github.com/agno-agi/agno) | 🟡 **68.3** | 43.6k | 📈 +68 | 167 | 4 days ago | `multi-agent` |
| 10 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.9** | 31.7k | 🚀 +106 | 276 | today | `tooling` |
| 11 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **65.2** | 5.1k | ↗️ +15 | 76 | 4 days ago | `multi-agent` |
| 12 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **64.6** | 53.4k | 🚀 +102 | 60 | 1 mo ago | `data-agent` |
| 13 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **60.8** | 28.9k | 📈 +22 | 50 | 14 days ago | `enterprise` |
| 14 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟡 **56.6** | 39.6k | 📈 +83 | 43 | 4 days ago | `optimization` |
| 15 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **48.8** | 21.9k | 🚀 +160 | 0 | 2 mo ago | `structured` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **45.6** | 31.0k | 🚀 +107 | 21 | 6 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **30.4** | 25.8k | 📈 +62 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **28.8** | 62.0k | 📈 +38 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.2** | 22.4k | 📈 +31 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (64.6)
- `enterprise`: **Semantic Kernel** (60.8)
- `experimental`: **Swarm** (10.2)
- `lightweight`: **Smolagents** (45.6)
- `memory`: **Letta** (30.4)
- `multi-agent`: **CrewAI** (78.0), **Agno** (68.3), **AG2** (65.2), **AutoGen** (28.8)
- `optimization`: **DSPy** (56.6)
- `orchestration`: **Claude Agent SDK** (85.8), **LangGraph** (80.3), **OpenAI Agents SDK** (79.3), **Google ADK** (75.9)
- `pipeline`: **Haystack** (71.2)
- `structured`: **PydanticAI** (48.8)
- `tooling`: **Composio** (67.9)
- `typescript`: **Mastra** (73.8)
- `web-agent`: **BrowserUse** (84.7)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Claude Agent SDK** | 100 | 100.0 | 89.4 | 100 | 11.4 | 62.1 |
| **BrowserUse** | 100 | 95.3 | 90.3 | 77.0 | 72.0 | 44.9 |
| **LangGraph** | 63.1 | 100.0 | 78.0 | 100 | 58.0 | 69.8 |
| **OpenAI Agents SDK** | 38.5 | 99.7 | 99.6 | 100 | 80.8 | 67.4 |
| **CrewAI** | 44.5 | 98.7 | 83.7 | 100 | 84.2 | 61.9 |

## 💡 Key Insights

- **Hottest framework**: Claude Agent SDK with a Pulse Score of 85.8
- **Fastest growing**: Claude Agent SDK gained +741 stars this week
- **Most active development**: Mastra with 2411 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Claude Agent SDK** [`v2.1.357`](https://github.com/anthropics/claude-code/releases/tag/v2.1.357) — today
- **LangGraph** [`1.3.6`](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6) — today
- **Composio** [`@composio/cli@0.6.10-beta.657`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.10-beta.657) — today *(pre-release)*
- **OpenAI Agents SDK** [`v0.29.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0) — 1 day ago
- **CrewAI** [`1.15.54`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 4 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 4 days ago
- **Agno** [`v3.3.5`](https://github.com/agno-agi/agno/releases/tag/v3.3.5) — 4 days ago
- **AG2** [`v1.4.4`](https://github.com/ag2ai/ag2/releases/tag/v1.4.4) — 4 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 5 days ago
- **Google ADK** [`v1.40.0`](https://github.com/google/adk-python/releases/tag/v1.40.0) — 5 days ago

## 🚀 Running Locally

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ai-agent-pulse.git
cd ai-agent-pulse

# Install dependencies
pip install -r requirements.txt

# Set your GitHub token (optional but recommended for higher rate limits)
export GITHUB_TOKEN=ghp_your_token_here

# Run the tracker
python tracker.py

# Generate the dashboard
python dashboard.py
```

## 📋 Adding a Framework

Edit `config.yaml` and add a new entry under `frameworks:`

```yaml
- name: MyFramework
  repo: owner/repo-name
  category: multi-agent
  description: A brief description
```

## ⚙️ How the Pulse Score Works

The Pulse Score (0–100) is a weighted composite of six signals:

| Signal | Weight | What It Measures |
|--------|--------|------------------|
| Star Velocity | 25% | 7-day and 30-day star growth rate |
| Release Freshness | 20% | Days since last release |
| Commit Activity | 20% | Commits in the last 4 weeks |
| Issue Health | 15% | Ratio of closed to total issues |
| Community | 10% | Total number of contributors |
| Fork Ratio | 10% | Forks relative to stars (engagement) |

---

*Powered by GitHub Actions • Data refreshed daily • Last run: 2026-12-23 13:26 UTC*