# 🏮 Hwanggeumru Chinese Restaurant Menu + AI Agent Chatbot

S3 static hosting + Lambda (Strands) + API Gateway + DynamoDB + Amazon Bedrock

## Architecture

```
Browser (S3) → API Gateway → Lambda (Strands Agent) → Bedrock Nova Lite
                                    ↕
                          DynamoDB (per-session conversation history)
```

---

## Required before deployment: enable Bedrock model access

1. AWS Console → search **Amazon Bedrock**
2. Left menu → **Model access**
3. Click **Manage model access**
4. Check **Amazon Nova Lite** → **Save changes**
5. Wait until Status becomes **Access granted** (usually 1–2 minutes)

> ⚠️ If you skip this step, the chatbot returns an `AccessDeniedException` error.

---

## Deployment Steps

### 1. Prerequisites
```bash
# Verify the AWS CLI is configured
aws sts get-caller-identity

# Install Node.js packages (first time only)
cd ~/Desktop/chinese-menu
npm install
```

### 2. Full deployment (all at once)
```bash
cd ~/Desktop/chinese-menu
chmod +x deploy.sh
./deploy.sh
```

When deployment finishes, the terminal prints:
```
🌏 Website:      http://chinese-menu-XXXXXXXXXXXX.s3-website-us-east-1.amazonaws.com
🤖 API endpoint: https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com/prod/chat
```

### 3. Check the S3 URL
```bash
# Saved in deployment-info.txt
cat ~/Desktop/chinese-menu/deployment-info.txt

# Or check directly with the AWS CLI
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "http://chinese-menu-${ACCOUNT_ID}.s3-website-us-east-1.amazonaws.com"
```

---

## Local Testing

### Run the React app locally
```bash
cd ~/Desktop/chinese-menu
npm start
# Check at http://localhost:3000
```

### Test the Lambda function directly
```bash
# Basic message test
aws lambda invoke \
  --function-name chinese-menu-agent \
  --payload '{"body":"{\"message\":\"How much is jajangmyeon?\",\"session_id\":\"test-123\"}","requestContext":{"http":{"method":"POST"}}}' \
  --cli-binary-format raw-in-base64-out \
  response.json --region us-east-1

cat response.json
```

### Call API Gateway directly
```bash
# After checking API_ENDPOINT in deployment-info.txt
API_ENDPOINT="https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com/prod/chat"

curl -X POST "${API_ENDPOINT}" \
  -H "Content-Type: application/json" \
  -d '{"session_id":"test-001","message":"How much is jajangmyeon?"}'
```

### Conversation history test ("What did I ask earlier?")
```bash
SESSION_ID="test-$(date +%s)"

# First question
curl -X POST "${API_ENDPOINT}" \
  -H "Content-Type: application/json" \
  -d "{\"session_id\":\"${SESSION_ID}\",\"message\":\"How much is tangsuyuk?\"}"

# Second question (history check)
curl -X POST "${API_ENDPOINT}" \
  -H "Content-Type: application/json" \
  -d "{\"session_id\":\"${SESSION_ID}\",\"message\":\"What did I ask earlier?\"}"
```

### Query DynamoDB conversation history directly
```bash
aws dynamodb query \
  --table-name chinese-menu-chat-history \
  --key-condition-expression "session_id = :sid" \
  --expression-attribute-values '{":sid":{"S":"test-001"}}' \
  --region us-east-1
```

---

## Project Structure

```
chinese-menu/
├── src/
│   ├── App.js          # Main menu-board component
│   └── ChatBot.js      # Floating chatbot widget (new)
├── lambda/
│   ├── handler.py      # Lambda handler (request/response handling)
│   ├── agent.py        # Strands Agent (Bedrock Nova Lite)
│   ├── db_utils.py     # DynamoDB utilities
│   └── requirements.txt
├── deploy.sh           # Full deployment script
├── README.md
└── package.json
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|------|------|------|
| `AccessDeniedException` | Bedrock model access not enabled | Follow the "enable Bedrock model access" steps above |
| CORS error | API Gateway CORS configuration | Re-run deploy.sh or check CORS in the API Gateway console |
| `Task timed out` | Lambda timeout exceeded | Check that the Lambda timeout is set to 60 seconds in the console |
| No chatbot response | API_ENDPOINT not set | Set `REACT_APP_API_ENDPOINT` in `.env.production` and rebuild |
| Layer build failed | pip version issue | Run `pip install --upgrade pip` and retry |

---

## Deleting resources (after the mission)

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION="us-east-1"

# Empty and delete the S3 bucket
aws s3 rm s3://chinese-menu-${ACCOUNT_ID} --recursive
aws s3 rb s3://chinese-menu-${ACCOUNT_ID}

# Delete the Lambda function
aws lambda delete-function --function-name chinese-menu-agent --region ${REGION}

# Delete the DynamoDB table
aws dynamodb delete-table --table-name chinese-menu-chat-history --region ${REGION}

# Delete API Gateway (after confirming API_ID)
API_ID=$(aws apigatewayv2 get-apis --region ${REGION} --query "Items[?Name=='chinese-menu-api'].ApiId" --output text)
aws apigatewayv2 delete-api --api-id ${API_ID} --region ${REGION}

# Delete the IAM role
aws iam delete-role-policy --role-name chinese-menu-lambda-role --policy-name chinese-menu-policy
aws iam delete-role --role-name chinese-menu-lambda-role
```
