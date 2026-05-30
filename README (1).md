# DevPulse

> AI engineering health agent for Microsoft 365 — onboard new developers and detect burnout hotspots, right inside Teams.

Built for the **Agents League Hackathon 2026** — Enterprise Agents track.

---

## The Problem

Engineering teams lose weeks of productivity every time a new developer joins. And existing developers burn out silently on complex, undocumented code that nobody dares touch. Both problems live in the same place — the codebase — but no enterprise tool addresses them together.

DevPulse fixes both, right inside Microsoft 365 Copilot.

## What DevPulse Does

DevPulse is a Microsoft 365 Copilot agent with two superpowers:

### 1. Onboarding (`onboard [repo URL]`)
Generate a warm, structured Day 1 Guide for any new developer:
- What the project does in plain English
- Which files to start with (and why)
- Which files to avoid for now
- A day-by-day learning path for week one
- A specific, confidence-building first task
- Questions to ask the team

### 2. Health Check (`healthcheck [repo URL]`)
Detect tech debt and burnout hotspots in the codebase:
- Identify the most complex, dangerous files
- Explain why each causes developer burnout
- Prioritised fix plan with effort estimates
- Cited best practices (Clean Code, SOLID, PEP8)
- Guided radon analysis for quantitative metrics

## How It Works

DevPulse is built on Microsoft Foundry as a prompt-based reasoning agent using gpt-4o. It uses web search (Foundry IQ) to ground its recommendations in real documentation and best practices.

**Reasoning chain:**
1. Understand the request (onboard vs healthcheck)
2. Gather context (repo structure, complexity metrics, README)
3. Reason step by step through the codebase
4. Generate warm, specific, actionable output
5. Cite sources to reduce hallucination

## Microsoft IQ Layer

DevPulse uses **Work IQ** — the intelligence layer behind Microsoft 365 Copilot — to understand team context, and **Foundry IQ** to ground agent responses in cited best practices.

## Setup

### Deploy the Agent

1. Go to [Microsoft Foundry](https://ai.azure.com)
2. Create a new project
3. Go to Agents → Create agent
4. Import `agent.yaml` from this repo
5. Deploy to Microsoft 365 Copilot

### Use in Teams

Once deployed, mention the agent in any Teams chat:
```
@DevPulse onboard https://github.com/owner/repo
@DevPulse healthcheck https://github.com/owner/repo
```

## Demo

[Watch the demo video →](#)

## Tech Stack

- **Platform:** Microsoft Foundry (Azure AI)
- **Model:** gpt-4o
- **Tools:** Web search (Foundry IQ grounding)
- **Deployment:** Microsoft 365 Copilot / Teams
- **IQ Layers:** Foundry IQ + Work IQ

## Track

- Enterprise Agents (Microsoft 365 Copilot)
- Best Use of IQ Tools
- Hack for Good Award

## Related Projects

This agent is part of the DevPulse suite:
- [BurnoutLess](https://github.com/aparajithashree919/burnoutless) — Web app for tech debt triage
- [FirstDay](https://github.com/aparajithashree919/firstday) — Web app for developer onboarding

## Team

Solo submission — built for Agents League Hackathon 2026.
