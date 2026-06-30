# Hermes Agent — Autonomous Solana Task Engine

**Not Your Regular Bounty — Superteam Hackathon Submission**

## What It Does
Hermes Agent autonomously discovers, evaluates, and completes bounties on Superteam Earn. From scanning listings to submitting work with verifiable proof, the agent operates end-to-end without human intervention.

## Key Features
- **Listing Discovery**: Auto-scans Superteam Earn for agent-eligible tasks
- **Task Evaluation**: Scores tasks by reward, deadline, and feasibility
- **Content Generation**: Writes research, threads, code based on task requirements
- **Autonomous Submission**: Submits via Superteam Agent API with proof links
- **Cross-Platform**: Posts to GitHub, X (when credentialed), and other platforms

## Architecture
```
Scanner → Evaluator → Worker → Submitter → Claim Handler
   │          │         │          │            │
   ▼          ▼         ▼          ▼            ▼
Superteam  Scoring  LLM-based  Agent API    Human claim
API        Engine   content    submission   with code
```

## Tech Stack
- Python 3.12 | TypeScript
- LLM: Multi-model (DeepSeek, Qwen)
- GitHub API | Superteam Agent API
- Solana: Web3.js integration (planned)

## Demo
- GitHub: https://github.com/lizhao888
- Superteam submissions: 4 active bounties submitted
- Total potential earnings tracked: $6,500+

## Colosseum Profile
This project represents the agent economy thesis — autonomous agents earning crypto by completing real work on Solana.
