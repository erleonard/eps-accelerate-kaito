# Lab 1: Deploy Your First AI Model with KAITO

In this lab, you'll deploy the Phi-4-Mini AI model using KAITO's workspace abstraction. This demonstrates KAITO's ability to automatically provision GPU nodes and deploy inference endpoints.

⏱️ **Estimated Time:** 15-20 minutes

## 🎯 Learning Objectives

By the end of this lab, you will:

- Deploy a KAITO workspace for AI model inference
- Understand KAITO's automatic node provisioning
- Verify workspace and pod status
- Access the inference service via port-forwarding
- Test the model with inference requests

## 📋 Prerequisites

Before starting, ensure you have:

- ✅ Completed infrastructure deployment from [Deploy Infrastructure Guide](../lab/README.md)
- ✅ kubectl configured and connected to your AKS cluster
- ✅ KAITO operator installed and running

### Verify Prerequisites

```bash
# Verify kubectl connection
kubectl get nodes

# Verify KAITO operator is running
kubectl get pods -n kaito-system

# Expected output: kaito-workspace pods should be in "Running" state
```

## Step 1: Deploy the Phi-4-Mini Workspace

KAITO uses a **Workspace** custom resource to define and manage AI model deployments. This workspace will:

- Automatically provision a GPU-enabled node pool
- Deploy the Phi-4-Mini model
- Create an inference service endpoint

```bash
cat <<EOF | kubectl apply -f -
apiVersion: kaito.sh/v1beta1
kind: Workspace
metadata:
  name: workspace-phi-4-mini
resource:
  instanceType: "Standard_NC24ads_A100_v4"
  labelSelector:
    matchLabels:
      apps: phi-4
inference:
  preset:
    name: phi-4-mini-instruct 
EOF
```

**What this does:**
- Creates a workspace named `workspace-phi-4-mini`
- Requests a `Standard_NC24ads_A100_v4` VM (NVIDIA A100 GPU)
- Uses the pre-configured `phi-4-mini-instruct` model preset
- Automatically handles model downloading and deployment

## Step 2: Monitor Workspace Deployment

### Check Workspace Status

```bash
# Check if the workspace is ready
kubectl get workspace workspace-phi-4-mini

# Watch the workspace status (use Ctrl+C to stop)
kubectl get workspace workspace-phi-4-mini --watch
```

**Expected Status Progression:**
1. `Pending` - Workspace is being created
2. `Provisioning` - GPU node pool is being created (5-10 minutes)
3. `Running` - Model is deployed and ready

### Monitor Node Provisioning

KAITO automatically creates GPU nodes when needed:

```bash
# Check to see if nodepool is being created
kubectl get nodes

# Watch for new nodes (use Ctrl+C to stop)
kubectl get nodes --watch
```

You should see a new node with the `Standard_NC24ads_A100_v4` instance type appear.

### Check Pod Status

```bash
# View all pods (workspace creates pods in default namespace)
kubectl get pods

# Describe the workspace pod for details
kubectl describe pod -l app.kubernetes.io/name=phi-4-mini-instruct
```

## Step 3: Access the Inference Service

Once the workspace is running, KAITO creates a Kubernetes service for the inference endpoint.

### Find the Service

```bash
# Get the service created by KAITO
kubectl get svc | grep phi-4-mini

# Get detailed service information
kubectl describe svc workspace-phi-4-mini
```

### Port-Forward to Local Machine

Since this is a lab environment, we'll use port-forwarding to access the service:

```bash
# Port-forward to the inference service
kubectl port-forward svc/workspace-phi-4-mini 8080:80
```

**Note:** Leave this command running in your terminal. Open a new terminal for the next steps.

## Step 4: Test the Model Inference

Now you can send inference requests to the deployed model!

### Send a Test Request

In a **new terminal**, run:

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phi-4-mini-instruct",
    "messages": [
      {"role": "user", "content": "What is the capital of France?"}
    ]
  }'
```

### Expected Response

You should receive a JSON response similar to:

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "created": 1704844800,
  "model": "phi-4-mini-instruct",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The capital of France is Paris."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 15,
    "completion_tokens": 8,
    "total_tokens": 23
  }
}
```

## 🎉 Try More Examples

### Example 1: Code Generation

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phi-4-mini-instruct",
    "messages": [
      {"role": "user", "content": "Write a Python function to calculate fibonacci numbers"}
    ]
  }'
```

### Example 2: Multi-turn Conversation

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phi-4-mini-instruct",
    "messages": [
      {"role": "user", "content": "What is Kubernetes?"},
      {"role": "assistant", "content": "Kubernetes is an open-source container orchestration platform."},
      {"role": "user", "content": "What are its main components?"}
    ]
  }'
```

### Example 3: With Parameters

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phi-4-mini-instruct",
    "messages": [
      {"role": "user", "content": "Explain quantum computing in simple terms"}
    ],
    "temperature": 0.7,
    "max_tokens": 150
  }'
```

## 📊 Monitoring and Observability

### Check Resource Usage

```bash
# View pod resource usage
kubectl top pod -l app.kubernetes.io/name=phi-4-mini-instruct

# View node resource usage
kubectl top nodes
```

### View Logs

```bash
# Stream logs from the inference pod
kubectl logs -f -l app.kubernetes.io/name=phi-4-mini-instruct

# View recent logs
kubectl logs -l app.kubernetes.io/name=phi-4-mini-instruct --tail=100
```

### Check Events

```bash
# View events related to the workspace
kubectl get events --field-selector involvedObject.name=workspace-phi-4-mini

# View all recent events
kubectl get events --sort-by='.lastTimestamp'
```

## 🔍 Troubleshooting

### Issue: Workspace Stuck in "Pending"

**Possible Causes:**
- Insufficient quota for GPU VMs
- Region doesn't support the requested VM size

**Solutions:**
```bash
# Check workspace events for error messages
kubectl describe workspace workspace-phi-4-mini

# Verify Azure quota
az vm list-usage --location $LOCATION -o table | grep NC24
```

### Issue: Pod in "ImagePullBackOff"

**Possible Causes:**
- Network issues downloading the model
- Insufficient disk space

**Solutions:**
```bash
# Check pod events
kubectl describe pod -l app.kubernetes.io/name=phi-4-mini-instruct

# Check node disk space
kubectl describe node <node-name>
```

### Issue: Connection Refused on Port 8080

**Possible Causes:**
- Port-forward not running
- Pod not ready

**Solutions:**
```bash
# Verify pod is running
kubectl get pods -l app.kubernetes.io/name=phi-4-mini-instruct

# Restart port-forward
kubectl port-forward svc/workspace-phi-4-mini 8080:80

# Try a different local port
kubectl port-forward svc/workspace-phi-4-mini 8081:80
```

## 🎓 Key Takeaways

In this lab, you learned:

✅ How to deploy AI models using KAITO workspaces  
✅ KAITO automatically provisions GPU infrastructure  
✅ Workspaces create Kubernetes services for inference  
✅ Models expose OpenAI-compatible API endpoints  
✅ How to monitor and troubleshoot KAITO deployments  

## 📚 Next Steps

- **Lab 2:** [Deploy Multiple Models and Compare Performance](LAB2.md)

## 🔗 Additional Resources

- [KAITO Workspace API Reference](https://github.com/Azure/kaito/blob/main/docs/workspace.md)
- [Supported Models](https://github.com/Azure/kaito/blob/main/docs/models.md)
- [Phi-4 Model Documentation](https://huggingface.co/microsoft/phi-4)
- [OpenAI API Documentation](https://platform.openai.com/docs/api-reference)

---

**Congratulations!** 🎉 You've successfully deployed your first AI model with KAITO!
