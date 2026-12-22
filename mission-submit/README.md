# Restaurant Menu-Board AI Agent Chatbot

A project that connects a **Strands-based AI agent chatbot** to a restaurant menu board (React) deployed on S3.
The chatbot answers questions about the menu, prices, recommendations, and allergies, and stores each session's conversation in DynamoDB so it can also answer follow-ups like
**"What did I ask earlier?"**.

---

## 🌏 Deployment URL

- **Website (S3)**: http://chinese-menu-<ACCOUNT_ID>.s3-website-us-east-1.amazonaws.com
- **API endpoint (API Gateway)**: `https://kfizxw20k9.execute-api.us-east-1.amazonaws.com/ask`

> Note: URL and resource IDs may change after a re-deploy if the lab environment is reset.

---

## 🧩 AWS Services Used (4)

| Service | Role |
|---|---|
| **S3** | Hosts the React menu board as a static website |
| **Lambda** | Runs the Strands agent (Python 3.12). Calls Bedrock Claude and handles tools |
| **API Gateway** | HTTP API. Web → `POST /ask` → Lambda proxy (with CORS) |
| **DynamoDB** | Stores and retrieves per-session conversation history in the `ChatHistory` table |

**Amazon Bedrock (Claude)** is also used as the LLM backend.

### How It Works
```
Browser (chatbot) ──POST /ask──▶ API Gateway ──▶ Lambda (Strands Agent)
                                                    │
                          ┌── get_chat_history ─────┤── Bedrock Claude (reasoning)
                          │   recommend_menu        │
                          │   get_menu              │
                          ▼                         ▼
                      DynamoDB (ChatHistory) ◀── store question/answer
```

### Agent Tools (@tool) — 3 total
- `get_chat_history(session_id)` — look up past conversation in DynamoDB → answers "What did I ask earlier?"
- `recommend_menu(people, allergies, budget)` — **handles allergy filtering deterministically in code**, then recommends a combination that fits the budget and party size
- `get_menu()` — returns the full menu list

---

## 📁 Submitted Files

| File | Description |
|---|---|
| `lambda_handler.py` | Lambda entry point + Strands agent + 3 tools + DynamoDB storage |
| `menu.json` | Menu data (packaged with the Lambda) |
| `deploy_lambda.sh` | Build and deploy the Lambda function (includes a manylinux build of the Strands dependency) |
| `deploy_infra.sh` | Create DynamoDB + API Gateway and redeploy the frontend (idempotent) |

---

## ▶️ How to Run

Prerequisites: AWS CLI logged in (`aws sts get-caller-identity` works), IAM role `Demo-lambda-role` exists, and access to the Bedrock Claude model is allowed.

```bash
# 1) Deploy Lambda (Strands + Bedrock)
chmod +x deploy_lambda.sh
./deploy_lambda.sh

# 2) Deploy infrastructure (DynamoDB + API Gateway + frontend redeploy)
chmod +x deploy_infra.sh
./deploy_infra.sh
```

- `deploy_infra.sh` first runs a smoke test (`POST /ask`) and verifies the `{"answer": ...}` response before replacing the frontend and deploying to S3.
- Both scripts are written to be **safe to re-run (idempotent)**.

### Verifying It Works
```bash
API="https://kfizxw20k9.execute-api.us-east-1.amazonaws.com/ask"
# Turn 1
curl -s -X POST "$API" -H 'content-type: application/json' \
  -d '{"question":"What is the most expensive menu item?","sessionId":"demo-1"}'
# Turn 2 — look up history
curl -s -X POST "$API" -H 'content-type: application/json' \
  -d '{"question":"What did I ask earlier?","sessionId":"demo-1"}'
```

---

## 🗺️ Region
All resources are deployed in **us-east-1**.
