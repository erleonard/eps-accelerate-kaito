
# Lab 2: Deploy LibreChat and Test AI Conversations

In this lab, you'll deploy LibreChat - a feature-rich web UI for AI conversations - connected to your KAITO Phi-4-Mini model. You'll then create an account and test various conversational scenarios.

⏱️ **Estimated Time:** 15-20 minutes

## 🎯 Learning Objectives

By the end of this lab, you will:

- Deploy a complete AI chat application stack (LibreChat + databases)
- Integrate LibreChat with KAITO inference endpoints
- Access the web interface via LoadBalancer
- Create a user account and manage conversations
- Test various prompt scenarios with the AI model
- Understand conversation persistence with PostgreSQL + pgvector

## 📋 Prerequisites

Before starting, ensure you have:

- ✅ Completed [Lab 1](LAB1.md) - Phi-4-Mini model deployed and running
- ✅ kubectl configured and connected to your AKS cluster
- ✅ KAITO workspace running: `kubectl get workspace workspace-phi-4-mini`

## Architecture Components

This deployment includes:

| Component | Purpose | Image |
|-----------|---------|-------|
| **LibreChat** | Web UI for AI conversations | `ghcr.io/danny-avila/librechat:latest` |
| **PostgreSQL + pgvector** | Conversation history & vector storage | `pgvector/pgvector:pg16` |
| **Redis** | Session caching | `redis:7-alpine` |
| **MongoDB** | Configuration & metadata | `mongo:7.0` |

## Step 1: Deploy Supporting Services

First, deploy the database and caching services that LibreChat requires.

### Create Secrets for LibreChat

```bash
# Generate secure random secrets
kubectl create secret generic librechat-secrets \
  --from-literal=JWT_SECRET="$(openssl rand -base64 32)" \
  --from-literal=JWT_REFRESH_SECRET="$(openssl rand -base64 32)" \
  --from-literal=CREDS_KEY="$(openssl rand -hex 32)" \
  --from-literal=CREDS_IV="$(openssl rand -hex 16)"
```

### Deploy the Complete Stack

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: librechat-config
data:
  DATABASE_URL: "postgresql://postgres:postgres123@postgres:5432/rag_demo"
  REDIS_URL: "redis://redis:6379"
  MONGO_URI: "mongodb://admin:admin123@mongodb:27017/admin"
  ALLOW_REGISTRATION: "true"
  ALLOW_SOCIAL_LOGIN: "false"
  DOMAIN_CLIENT: "http://localhost:3080"
  DOMAIN_SERVER: "http://localhost:3080"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: librechat-config
data:
  librechat.yaml: |
    version: 1.2.1
    cache: true
    endpoints:
      custom:
        - name: "KAITO Phi-4-Mini"
          apiKey: "not-required"
          baseURL: "http://workspace-phi-4-mini.default.svc.cluster.local/v1"
          models:
            default: ["phi-4-mini-instruct"]
            fetch: false
          titleConvo: true
          titleModel: "phi-4-mini-instruct"
          summarize: false
          summaryModel: "phi-4-mini-instruct"
          forcePrompt: false
          modelDisplayLabel: "KAITO Phi-4-Mini"
---
# PostgreSQL Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: pgvector/pgvector:pg16
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          value: "postgres123"
        - name: POSTGRES_DB
          value: "rag_demo"
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: postgres-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
  - protocol: TCP
    port: 5432
    targetPort: 5432
  type: ClusterIP
---
# Redis Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        volumeMounts:
        - name: redis-storage
          mountPath: /data
      volumes:
      - name: redis-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
  ports:
  - protocol: TCP
    port: 6379
    targetPort: 6379
  type: ClusterIP
---
# MongoDB Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:7.0
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          value: "admin"
        - name: MONGO_INITDB_ROOT_PASSWORD
          value: "admin123"
        volumeMounts:
        - name: mongodb-storage
          mountPath: /data/db
      volumes:
      - name: mongodb-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb
spec:
  selector:
    app: mongodb
  ports:
  - protocol: TCP
    port: 27017
    targetPort: 27017
  type: ClusterIP
---
# LibreChat Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: librechat
spec:
  replicas: 2
  selector:
    matchLabels:
      app: librechat
  template:
    metadata:
      labels:
        app: librechat
    spec:
      containers:
      - name: librechat
        image: ghcr.io/danny-avila/librechat:latest
        ports:
        - containerPort: 3080
        env:
        - name: CONFIG_PATH
          value: "/app/librechat.yaml"
        envFrom:
        - configMapRef:
            name: librechat-config
        - secretRef:
            name: librechat-secrets
        volumeMounts:
        - name: config
          mountPath: /app/librechat.yaml
          subPath: librechat.yaml
      volumes:
      - name: config
        configMap:
          name: librechat-config
---
apiVersion: v1
kind: Service
metadata:
  name: librechat
spec:
  selector:
    app: librechat
  ports:
  - protocol: TCP
    port: 3080
    targetPort: 3080
  type: LoadBalancer
EOF
```

**What this deploys:**
- PostgreSQL with pgvector extension for conversation storage
- Redis for session management
- MongoDB for application configuration
- LibreChat with 2 replicas for high availability
- LoadBalancer service for external access

## Step 2: Wait for Deployment and Get External IP

### Monitor Pod Status

```bash
# Watch all pods come online (use Ctrl+C to stop)
kubectl get pods --watch

# Check specific deployments
kubectl get pods -l app=librechat
kubectl get pods -l app=postgres
kubectl get pods -l app=redis
kubectl get pods -l app=mongodb
```

Wait until all pods show `Running` status (this may take 2-3 minutes).

### Get the LoadBalancer External IP

```bash
# Get the external IP address
kubectl get svc librechat

# Wait for EXTERNAL-IP to be assigned (watch mode)
kubectl get svc librechat --watch
```

**Example output:**
```
NAME        TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)          AGE
librechat   LoadBalancer   10.0.143.25    52.226.77.123    3080:31234/TCP   2m
```

### Save the External IP

```bash
# Save the IP for easy access
export LIBRECHAT_URL=$(kubectl get svc librechat -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "LibreChat URL: http://$LIBRECHAT_URL:3080"
```

## Step 3: Access LibreChat Web Interface

### Open in Browser

Open your browser and navigate to:

```
http://<EXTERNAL-IP>:3080
```

Or use the environment variable:

```bash
# Linux/WSL
xdg-open "http://$LIBRECHAT_URL:3080"

# macOS
open "http://$LIBRECHAT_URL:3080"

# Windows (PowerShell)
start "http://$LIBRECHAT_URL:3080"
```

You should see the LibreChat login page.

## Step 4: Create Your Account

### Register a New Account

1. Click **"Sign up"** on the login page
2. Fill in the registration form:
   - **Full Name:** Your name
   - **Username:** Choose a username
   - **Email:** Your email address
   - **Password:** Create a secure password
   - **Confirm Password:** Re-enter password
3. Click **"Submit"** to create your account

### Login

After registration, you'll be automatically logged in and see the chat interface.

**Interface Overview:**
- **Left Sidebar:** Conversation history
- **Center:** Chat messages and input box
- **Top Bar:** Model selection and settings
- **Model Dropdown:** Select "KAITO Phi-4-Mini"

## Step 5: Test AI Conversations

Now let's test the AI model with various prompts!

### Test 1: Basic Question

**Prompt:**
```
What is Kubernetes and why is it important for AI workloads?
```

**Expected Behavior:**
- Response appears in chat window
- Answer is coherent and relevant
- Conversation is saved in sidebar

### Test 2: Code Generation

**Prompt:**
```
Write a Python function that connects to a PostgreSQL database using pgvector and performs a similarity search.
```

**What to observe:**
- Code formatting with syntax highlighting
- Proper Python syntax
- Relevant libraries (psycopg2, pgvector)

### Test 3: Multi-turn Conversation

**Conversation flow:**

**Turn 1:**
```
Explain what KAITO does in Azure Kubernetes Service
```

**Turn 2:**
```
How does it differ from manually deploying models on Kubernetes?
```

**Turn 3:**
```
What are the main benefits for enterprise deployments?
```

**What to observe:**
- Model maintains context across turns
- Answers reference previous conversation
- Conversation thread appears in sidebar

### Test 4: Technical Explanation

**Prompt:**
```
Explain the architecture of a production-ready AI inference system on Kubernetes, including networking, storage, and GPU scheduling.
```

**What to observe:**
- Detailed technical response
- Structured explanation
- Relevant to enterprise deployments

### Test 5: Problem Solving

**Prompt:**
```
I'm deploying an AI model on AKS with KAITO and pods are stuck in Pending state. What could be the causes and how do I troubleshoot this?
```

**What to observe:**
- Practical troubleshooting steps
- kubectl commands
- Common causes and solutions

### Test 6: Comparison Request

**Prompt:**
```
Compare the benefits and drawbacks of using KAITO versus deploying AI models directly with Helm charts.
```

**What to observe:**
- Balanced comparison
- Multiple perspectives
- Structured response

## Step 6: Explore LibreChat Features

### Create Multiple Conversations

1. Click **"New Chat"** button (top-left)
2. Start a new conversation with a different topic
3. Switch between conversations using the sidebar
4. Notice all conversations are persisted

### Edit Conversation Titles

1. Hover over a conversation in the sidebar
2. Click the edit icon
3. Rename the conversation
4. Changes are saved automatically

### Search Conversations

1. Use the search box in the sidebar
2. Search for keywords from your conversations
3. Click on results to navigate to specific messages

### Model Settings (Optional)

1. Click the settings icon (gear) next to model selector
2. Adjust parameters:
   - **Temperature:** 0.7 (creativity/randomness)
   - **Top P:** 0.9 (nucleus sampling)
   - **Max Tokens:** 2048 (response length)
3. Test how settings affect responses

## 📊 Verify Backend Integration

### Check Database Connections

```bash
# Verify LibreChat can connect to PostgreSQL
kubectl logs -l app=librechat --tail=50 | grep -i postgres

# Check Redis connection
kubectl logs -l app=librechat --tail=50 | grep -i redis

# Verify conversation storage
kubectl exec -it deploy/postgres -- psql -U postgres -d rag_demo -c "SELECT COUNT(*) FROM conversations;"
```

### Monitor KAITO Model Requests

In a new terminal, watch the KAITO model logs:

```bash
# Stream logs from Phi-4-Mini inference pod
kubectl logs -f -l app.kubernetes.io/name=phi-4-mini-instruct
```

As you send messages in LibreChat, you'll see inference requests in real-time!

## 🎨 Advanced Testing Scenarios

### Scenario 1: Long Context Conversation

Create a conversation with 10+ turns to test:
- Context retention
- Response quality over time
- Database persistence

### Scenario 2: Concurrent Users

Open LibreChat in multiple browser tabs (or incognito windows):
- Create different accounts
- Send simultaneous requests
- Verify isolated conversations

### Scenario 3: Special Characters and Code

Test with:
- Multi-line code blocks
- SQL queries
- JSON/YAML configurations
- Mathematical equations

### Scenario 4: Conversation Export (if available)

1. Complete a conversation
2. Look for export options in LibreChat UI
3. Save conversation history

## 🔍 Troubleshooting

### Issue: Cannot Access LibreChat URL

**Symptoms:** Browser cannot connect to `http://<EXTERNAL-IP>:3080`

**Solutions:**
```bash
# Verify LoadBalancer is assigned an IP
kubectl get svc librechat

# Check if pods are running
kubectl get pods -l app=librechat

# Check pod logs for errors
kubectl logs -l app=librechat --tail=100

# Verify firewall rules (Azure NSG)
# Ensure port 3080 is allowed from your IP
```

### Issue: Registration Fails

**Symptoms:** Error message when creating account

**Solutions:**
```bash
# Check database connectivity
kubectl logs -l app=librechat | grep -i "database\|postgres"

# Verify PostgreSQL pod is running
kubectl get pod -l app=postgres

# Check environment variables
kubectl describe deploy librechat | grep -i "environment"
```

### Issue: Chat Responses Not Appearing

**Symptoms:** Messages sent but no AI response

**Solutions:**
```bash
# Verify KAITO workspace is running
kubectl get workspace workspace-phi-4-mini

# Check LibreChat config
kubectl get cm librechat-config -o yaml

# Test KAITO endpoint directly (from previous lab)
kubectl port-forward svc/workspace-phi-4-mini 8080:80
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "phi-4-mini-instruct", "messages": [{"role": "user", "content": "test"}]}'
```

### Issue: Slow Response Times

**Symptoms:** Long delays between request and response

**Solutions:**
```bash
# Check KAITO pod resource usage
kubectl top pod -l app.kubernetes.io/name=phi-4-mini-instruct

# Check GPU utilization (if on GPU node)
kubectl exec -it <phi-4-pod-name> -- nvidia-smi

# Scale LibreChat for load balancing
kubectl scale deploy librechat --replicas=3
```

## 🧹 Cleanup

When you're done with all labs, delete the entire resource group to remove all Azure resources and **avoid ongoing charges**.

```bash
# Set your resource group name (use the same value from deployment)
export RESOURCE_GROUP="kaito-lab-rg"

# Delete the resource group (this removes everything: AKS, VNet, NAT Gateway, ACR, etc.)
az group delete \
  --name $RESOURCE_GROUP \
  --yes
```

**What gets deleted:**
- ✅ AKS cluster (including all workloads, pods, and services)
- ✅ KAITO workspaces and AI models
- ✅ GPU node pools
- ✅ Virtual Network and NAT Gateway
- ✅ Azure Container Registry
- ✅ Managed Identity
- ✅ Azure Monitor workspace
- ✅ All associated resources

## 🎓 Key Takeaways

In this lab, you learned:

✅ How to deploy a full-stack AI chat application on AKS  
✅ Integration patterns between web UIs and KAITO endpoints  
✅ Using LoadBalancer for external access to services  
✅ Managing conversations with PostgreSQL + pgvector  
✅ Testing various AI prompt scenarios  
✅ Monitoring application and inference logs  

##  Additional Resources

- [LibreChat Documentation](https://docs.librechat.ai/)
- [pgvector Documentation](https://github.com/pgvector/pgvector)
- [KAITO Custom Endpoints](https://github.com/Azure/kaito/blob/main/docs/inference/README.md)
- [AKS LoadBalancer Service](https://learn.microsoft.com/azure/aks/load-balancer-standard)

---

**Congratulations!** 🎉 You've successfully deployed and tested a production-ready AI chat application!