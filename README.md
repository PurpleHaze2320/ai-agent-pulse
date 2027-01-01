# 🔬 AI Agent Framework Pulse Tracker

[![Daily Update](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml/badge.svg)](https://github.com/PurpleHaze2320/ai-agent-pulse/actions/workflows/track.yml)
[![Frameworks Tracked](https://img.shields.io/badge/frameworks-19-blue)](https://github.com/PurpleHaze2320/ai-agent-pulse)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/PurpleHaze2320/ai-agent-pulse?style=social)](https://github.com/PurpleHaze2320/ai-agent-pulse/stargazers)

> Automated daily tracking of the AI agent framework ecosystem's health, momentum, and trends.
> Last updated: **2027-01-01 14:45 UTC** | Tracking **19** frameworks

## How It Works

This bot runs daily via GitHub Actions and collects metrics from the GitHub API for the most important
AI agent frameworks. It computes a **Pulse Score** (0-100) based on six weighted signals: star velocity,
release freshness, issue health, commit activity, community size, and fork engagement. The result is
a living dashboard that shows which frameworks are gaining momentum and which are losing steam.

## 🏆 Pulse Leaderboard

| Rank | Framework | Pulse | Stars | ⭐ 7d | Commits (4w) | Last Release | Category |
|------|-----------|-------|-------|-------|--------------|--------------|----------|
| 1 | [BrowserUse](https://github.com/browser-use/browser-use) | 🟢 **89.1** | 124.8k | 🚀 +491 | 113 | 23 days ago | `web-agent` |
| 2 | [Claude Agent SDK](https://github.com/anthropics/claude-code) | 🟢 **85.2** | 161.2k | 🚀 +769 | 113 | 8 days ago | `orchestration` |
| 3 | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 🟢 **78.2** | 31.7k | 🚀 +173 | 394 | 8 days ago | `orchestration` |
| 4 | [LangGraph](https://github.com/langchain-ai/langgraph) | 🟢 **77.8** | 47.1k | 🚀 +306 | 88 | 3 days ago | `orchestration` |
| 5 | [CrewAI](https://github.com/crewAIInc/crewAI) | 🟢 **77.8** | 62.5k | 🚀 +213 | 169 | 4 days ago | `multi-agent` |
| 6 | [DSPy](https://github.com/stanfordnlp/dspy) | 🟢 **74.3** | 39.9k | 🚀 +266 | 104 | 13 days ago | `optimization` |
| 7 | [Google ADK](https://github.com/google/adk-python) | 🟢 **73.8** | 22.9k | 📈 +82 | 337 | 14 days ago | `orchestration` |
| 8 | [Mastra](https://github.com/mastra-ai/mastra) | 🟢 **71.1** | 30.5k | 📈 +78 | 1897 | 14 days ago | `typescript` |
| 9 | [Haystack](https://github.com/deepset-ai/haystack) | 🟡 **69.5** | 27.4k | 📈 +33 | 199 | 21 days ago | `pipeline` |
| 10 | [Agno](https://github.com/agno-agi/agno) | 🟡 **67.8** | 43.7k | 📈 +51 | 138 | 1 day ago | `multi-agent` |
| 11 | [Composio](https://github.com/ComposioHQ/composio) | 🟡 **67.8** | 31.9k | 🚀 +107 | 164 | 1 day ago | `tooling` |
| 12 | [AG2](https://github.com/ag2ai/ag2) | 🟡 **66.8** | 5.2k | ↗️ +12 | 83 | 1 day ago | `multi-agent` |
| 13 | [PydanticAI](https://github.com/pydantic/pydantic-ai) | 🟡 **66.1** | 22.0k | 📈 +95 | 1749 | 2 mo ago | `structured` |
| 14 | [LlamaIndex](https://github.com/run-llama/llama_index) | 🟡 **52.6** | 53.4k | 📈 +46 | 14 | 1 mo ago | `data-agent` |
| 15 | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 🟡 **52.3** | 28.9k | ↗️ +14 | 12 | 23 days ago | `enterprise` |
| 16 | [Smolagents](https://github.com/huggingface/smolagents) | 🟡 **44.0** | 31.1k | 📈 +97 | 16 | 8 days ago | `lightweight` |
| 17 | [Letta](https://github.com/letta-ai/letta) | 🟠 **29.6** | 25.9k | 📈 +58 | 0 | 7 mo ago | `memory` |
| 18 | [AutoGen](https://github.com/microsoft/autogen) | 🟠 **27.3** | 62.0k | 📉 +-6 | 0 | 1y ago | `multi-agent` |
| 19 | [Swarm](https://github.com/openai/swarm) | 🔴 **10.7** | 22.4k | 📈 +44 | 0 | — | `experimental` |

## 📂 By Category

- `data-agent`: **LlamaIndex** (52.6)
- `enterprise`: **Semantic Kernel** (52.3)
- `experimental`: **Swarm** (10.7)
- `lightweight`: **Smolagents** (44.0)
- `memory`: **Letta** (29.6)
- `multi-agent`: **CrewAI** (77.8), **Agno** (67.8), **AG2** (66.8), **AutoGen** (27.3)
- `optimization`: **DSPy** (74.3)
- `orchestration`: **Claude Agent SDK** (85.2), **OpenAI Agents SDK** (78.2), **LangGraph** (77.8), **Google ADK** (73.8)
- `pipeline`: **Haystack** (69.5)
- `structured`: **PydanticAI** (66.1)
- `tooling`: **Composio** (67.8)
- `typescript`: **Mastra** (71.1)
- `web-agent`: **BrowserUse** (89.1)

## 🔍 Top 5 — Score Breakdown

| Framework | Star Velocity | Release Freshness | Issue Health | Commit Activity | Community | Fork Ratio |
|-----------|:---:|:---:|:---:|:---:|:---:|:---:|
| **BrowserUse** | 100 | 92.3 | 92.8 | 100 | 72.0 | 45.0 |
| **Claude Agent SDK** | 100 | 97.3 | 89.6 | 100 | 11.4 | 61.9 |
| **OpenAI Agents SDK** | 35.6 | 97.3 | 99.9 | 100 | 81.0 | 67.4 |
| **LangGraph** | 64.1 | 99.0 | 77.4 | 88.0 | 58.0 | 69.9 |
| **CrewAI** | 45.5 | 98.7 | 80.4 | 100 | 84.4 | 62.3 |

## 💡 Key Insights

- **Hottest framework**: BrowserUse with a Pulse Score of 89.1
- **Fastest growing**: Claude Agent SDK gained +769 stars this week
- **Most active development**: Mastra with 1897 commits in the last 4 weeks
- **⚠️ Archived**: AutoGen
- **Stale releases**: AutoGen, Swarm haven't released in a while

## 📦 Recent Releases

- **Agno** [`v3.3.7`](https://github.com/agno-agi/agno/releases/tag/v3.3.7) — 1 day ago
- **AG2** [`v1.4.5`](https://github.com/ag2ai/ag2/releases/tag/v1.4.5) — 1 day ago
- **Composio** [`@composio/cli@0.6.11-beta.668`](https://github.com/ComposioHQ/composio/releases/tag/@composio/cli@0.6.11-beta.668) — 1 day ago *(pre-release)*
- **LangGraph** [`checkpointpostgres==3.3.1`](https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1) — 3 days ago
- **CrewAI** [`1.15.56`](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56) — 4 days ago
- **Smolagents** [`v1.26.2`](https://github.com/huggingface/smolagents/releases/tag/v1.26.2) — 8 days ago
- **OpenAI Agents SDK** [`v0.30.0`](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 8 days ago
- **Claude Agent SDK** [`v2.1.358`](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) — 8 days ago
- **DSPy** [`3.5.1`](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 13 days ago
- **Mastra** [`@mastra/core@1.91.0`](https://github.com/mastra-ai/mastra/releases/tag/@mastra/core@1.91.0) — 14 days ago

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

*Powered by GitHub Actions • Data refreshed daily • Last run: 2027-01-01 14:45 UTC*