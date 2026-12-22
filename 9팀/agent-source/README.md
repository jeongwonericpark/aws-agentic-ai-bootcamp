# Morning Meeting RFQ - Agent Source Code

## Agents

### 1. common.py
Shared utility functions
- `create_a2a_task()`: create an A2A message
- `invoke_lambda_agent()`: invoke a Lambda agent
- `cors_response()`: response with CORS headers

### 2. coordinator.py
Meeting-chair agent
- Calls the production / quality / materials agents
- Detects conflicts and generates the briefing with Bedrock
- Decides whether to trigger an RFQ

### 3. production_agent.py
Production agent
- Queries production plans
- Reports plans in progress

### 4. quality_agent.py
Quality agent
- Queries quality data
- Filters items with a defect rate of 4% or higher

### 5. material_agent.py
Materials agent
- Checks inventory
- Calculates requirements from the BOM
- Detects items with insufficient stock

### 6. purchase_agent.py
Purchasing agent
- Creates RFQs
- Calls the Supplier A/B agents
- Compares quotes and recommends a supplier

### 7. supplier_a_agent.py
Supplier A agent (low price / long lead time)
- Queries the price list
- Returns a quote (7-day delivery)

### 8. supplier_b_agent.py
Supplier B agent (high price / short lead time)
- Queries the price list
- Returns a quote (3-day delivery)

## Deployment
AWS Lambda Functions (us-east-1):
- morning-coordinator
- morning-production-agent
- morning-quality-agent
- morning-material-agent
- morning-purchase-agent
- morning-supplier-a-agent
- morning-supplier-b-agent

## A2A Communication Structure
```
Coordinator
    ├─> Production Agent
    ├─> Quality Agent
    ├─> Material Agent
    └─> Purchase Agent
            ├─> Supplier A Agent
            └─> Supplier B Agent
```

## Environment Variables
- ORDERS_TABLE
- INVENTORY_TABLE
- BOM_TABLE
- PRODUCTION_PLAN_TABLE
- QUALITY_TABLE
- SUPPLIER_CATALOG_TABLE
- AGENT_LOGS_TABLE
- QUOTES_TABLE
- BRIEFINGS_TABLE
- BEDROCK_MODEL_ID
- BEDROCK_REGION
