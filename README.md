# AWS Agentic AI Bootcamp Projects

A collection of projects completed during the government-sponsored **AWS Agentic AI Bootcamp** at Kyungpook National University.
I designed and implemented agent systems using AWS serverless services (Lambda, API Gateway, DynamoDB, S3) and generative AI (Amazon Bedrock, Strands SDK).

> ⚠️ Identifying details such as AWS account IDs and API endpoints in the deployment scripts are masked as `<ACCOUNT_ID>` and `<API_ID>`.

## Projects

### 🍽️ chinese-menu — Menu-Board AI Chatbot (Full Stack)
An AI recommendation and ordering chatbot for a restaurant menu board. The most complete assignment of the bootcamp.
- **Frontend**: React (`src/`) — menu recommendation form, shopping cart, and chatbot UI
- **Backend**: AWS Lambda + Strands SDK agent (`lambda/`) — Bedrock Claude responses, conversation history in DynamoDB
- **Infrastructure**: API Gateway HTTP API, S3 static hosting (`deploy*.sh`)

### 🏭 Team 9 — Manufacturing A2A Multi-Agent System
An Agent-to-Agent collaboration system for a "morning production meeting × automated quoting/RFQ" scenario.
- [`9팀/agent-source/`](9팀/agent-source/) — coordinator + materials, production, purchasing, quality, and supplier (A/B) agents
- Includes presentation slides

### 📓 Day 1 — Strands Agentic AI Hands-on
Day-1 bootcamp practice notebooks in [`1일차/`](1일차/) (Strands agents, Bedrock pipelines/swarms).
`Task.ipynb`, `jeongwon.ipynb` (outputs cleaned up).

### 🧪 happybanjum-lab — Agent Memory Lab
Hands-on code for agent session memory (AgentCore Memory).

### 📦 mission-submit — Mission Submission
Menu-chatbot infrastructure deployment scripts and menu data.

### 📝 Practice Assignments
Individual practice assignments in [`실습과제/`](실습과제/) — Lambda handler implementation task and presentation slides.

## Certificates

Certificates for the courses completed during the bootcamp (**2026.06.29 – 2026.07.08**). The original PDFs are in [`certificates/`](certificates/), and each link below opens the file directly on GitHub.

| Course | Completion Date | Issuer | Certificate |
| --- | --- | --- | --- |
| **Agentic AI Foundations** | 2026.06.29 (1 day) | AWS Training and Certification | [PDF](certificates/AWS_Agentic_AI_Foundations_2026-06-29.pdf) |
| **Developing on AWS** | 2026.07.02 (3 days) | AWS Training and Certification | [PDF](certificates/AWS_Developing_on_AWS_2026-07-02.pdf) |
| **Developing Generative AI Applications on AWS** | 2026.07.06 (Session 1, 07.03–07.06) · 2026.07.08 (Session 2, 07.07–07.08) | AWS Training and Certification | [Session 1 PDF](certificates/AWS_Developing_Generative_AI_Applications_2026-07-06.pdf) · [Session 2 PDF](certificates/AWS_Developing_Generative_AI_Applications_2026-07-08.pdf) |
| **AWS Agent AI Intensive Talent Development Program** | 2026.07.08 (program: 06.29–07.08) | Squarenet Co., Ltd. (powered by AWS) | [PDF](certificates/AWS_Agent_AI_몰입형_인재양성_교육프로그램_수료증_박정원.pdf) |

## Tech Stack
`AWS Lambda` · `API Gateway` · `DynamoDB` · `S3` · `Amazon Bedrock (Claude)` · `Strands SDK` · `React` · `Python`

---
Jeongwon Park (Kyungpook National University, Electronics Engineering — AI Track)
