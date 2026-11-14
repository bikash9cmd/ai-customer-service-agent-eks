# AI Customer Service Agents on Amazon EKS

> **Tech stack:** Python · Strands Agents SDK · Amazon EKS (Auto Mode) · vLLM on AWS Inferentia2 · LiteLLM · Amazon Bedrock · Bedrock AgentCore · Milvus · Neo4j · MCP · A2A · Langfuse · Chainlit · Terraform

A customer service agent for a fictional online shop ("AnyCompany Shop"), built step by step on Kubernetes. Each step adds one production capability: tool calling, tracing, retrieval, memory, MCP tools, multi-agent routing, a knowledge graph and automated evaluation.

The same agent is built on **two tracks**, so the trade-offs are easy to compare:

| | Self-managed GenAI | Integrated GenAI |
|---|---|---|
| **LLM** | Qwen2.5-3B served by **vLLM on Inferentia2** (`inf2.xlarge`) inside the cluster | **Amazon Nova 2 Lite** on Bedrock |
| **Memory** | Milvus collection keyed by actor and session | **Bedrock AgentCore Memory** |
| **Extra tools** | Self-hosted **MCP server** | AgentCore **Code Interpreter** and **Browser** sandboxes |
| **Evaluation** | Langfuse traces | Langfuse + **AgentCore Evaluations** (LLM-as-judge) |

Both tracks call the model through **LiteLLM**, an OpenAI-compatible gateway. Switching between a self-hosted model and Bedrock only changes `model_id`; the agent code stays the same.

Built during the AWS BeSA (Become a Solutions Architect) Cohort 10 agentic AI workshop.

---

## Architecture

```text
                           ┌──────────────────────── Amazon EKS (Auto Mode) ─────────────────────────┐
                           │                                                                         │
  Browser ──ALB──▶ Chainlit UI ──HTTP /chat──▶ customer-agent (Strands, FastAPI, streaming)          │
                           │                        │        │          │            │               │
                           │                        │        │          │            └──▶ Langfuse   │
                           │                        │        │          │                 (traces)   │
                           │                        │        │          └──▶ Milvus / Neo4j          │
                           │                        │        │               (RAG, memory, graph)    │
                           │                        │        └──▶ MCP server (orders, inventory,     │
                           │                        │             returns)                           │
                           │                        ▼                                                │
                           │                    LiteLLM ──▶ vLLM + Qwen2.5-3B on Inferentia2         │
                           │                        │                                                │
                           └────────────────────────┼────────────────────────────────────────────────┘
                                                    ▼
                                    Amazon Bedrock (Nova 2 Lite, Claude Sonnet 4.5 judge)
                                    Bedrock AgentCore (Memory, Code Interpreter, Browser, Evaluations)
```

Multi-agent labs replace the single agent with an **orchestrator** that routes requests over the **A2A protocol** to specialist agents (order, product, sandbox).

---

## Modules

Each module is a self-contained agent image: `agent.py`, `server.py` (FastAPI with streaming `/chat` and `/healthz`), `tools.py`, a `Dockerfile` and a `k8s.yaml` manifest.

### Self-managed track: `modules/20-self-managed/`

| Module | What it adds |
|---|---|
| `200-strands-agents` | A Strands agent on Qwen2.5-3B with a `lookup_order` tool, served by FastAPI |
| `300-observability-langfuse` | OpenTelemetry tracing of every model call and tool call into Langfuse |
| `400-rag-milvus` | `search_products` over a `product_catalog` collection in Milvus. Embeddings use all-MiniLM-L6-v2 via **fastembed (ONNX)**, which keeps the image small (no PyTorch) |
| `500-memory-milvus` | Conversation memory: each turn is stored in Milvus and recalled by `actor_id` + `session_id` |
| `600-agent-tools-mcp` | A separate **MCP server** exposing `lookup_order`, `check_inventory` and `initiate_return`, consumed through Strands' `MCPClient` |
| `700-multi-agent-a2a` | An orchestrator that delegates to **order** and **product** specialist agents over A2A |
| `800-knowledge-graph` | **Neo4j** graph tools: order lookup, customer history, product recommendations and product policies |

### Integrated track: `modules/30-integrated/`

| Module | What it adds |
|---|---|
| `100-strands-bedrock` | The same agent on **Amazon Nova 2 Lite** via LiteLLM, with no model hosting |
| `200-observability-langfuse` | Langfuse tracing on the Bedrock-backed agent |
| `300-memory-agentcore` | Conversation memory in managed **AgentCore Memory** |
| `400-managed-tools` | `run_python` in the **AgentCore Code Interpreter** and `fetch_webpage` in a headless **AgentCore Browser**, both sandboxed |
| `500-multi-agent-a2a` | An orchestrator routing to **order** and **sandbox** specialists over A2A |
| `550-evaluation-agentcore` | Exports traces to Langfuse **and** AWS X-Ray, so **AgentCore Evaluations** can score conversations with an LLM judge (Claude Sonnet 4.5) |

### Chat UI: `modules/ui/`

A **Chainlit** app with one dropdown profile per agent service (self-managed or integrated, single agent or multi-agent). It keeps a stable session ID per browser session so the memory labs can recall earlier turns.

---

## Infrastructure: `terraform/`

The whole platform is defined in Terraform:

| File | Provisions |
|---|---|
| `vpc.tf`, `base.tf` | VPC and an **EKS Auto Mode** cluster (Kubernetes 1.35) |
| `inferentia.tf` | An Inferentia2 node pool and the **vLLM Neuron** deployment serving Qwen2.5-3B |
| `litellm.tf` | LiteLLM (Helm) routing `qwen2-5-3b-neuron`, `nova-lite` and `claude-sonnet-4-5` |
| `addons.tf` | EKS Blueprints add-ons, ALB ingress class, EBS storage class and **Milvus** (Helm) |
| `langfuse.tf`, `neo4j.tf` | Langfuse and Neo4j (Helm) |
| `agentcore.tf`, `agentcore_tools.tf` | AgentCore Memory, Code Interpreter and Browser |
| `agentcore-evaluations.tf` | Evaluation roles, CloudWatch Transaction Search and judge-model access |
| `ecr.tf`, `codebuild-images.tf` | ECR repositories and a CodeBuild project that builds every module image |
| `chatui.tf` | Chainlit deployment behind an internet-facing ALB |

**Security choices**
- Pods get AWS permissions through **EKS Pod Identity**, scoped per workload (agent, LiteLLM, evaluation). No static keys.
- `allowed_ingress_cidrs` has **no default**, so the UI and LiteLLM ingresses are never silently opened to `0.0.0.0/0`.
- The LiteLLM master key and the Neo4j password are generated with `random_password`.
- The image build bucket blocks all public access.

---

## Getting started

**Prerequisites:** an AWS account with Bedrock model access (Nova 2 Lite, Claude Sonnet 4.5), Inferentia2 quota, Terraform, the AWS CLI and kubectl.

```bash
cd terraform
terraform init
terraform apply -var='allowed_ingress_cidrs=["<your-ip>/32"]'

# point kubectl at the cluster (exact command is printed as an output)
terraform output -raw configure_kubectl | bash
```

Terraform builds all agent images with CodeBuild and pushes them to ECR. Then deploy a module, for example the RAG lab:

```bash
kubectl apply -f modules/20-self-managed/400-rag-milvus/customer-agent/k8s.yaml
```

Open the Chainlit UI from the ALB address and pick the matching agent profile. Ask, for example: *"My order ORD-12345 hasn't arrived. Can you check it?"*

To run an agent locally against a LiteLLM endpoint:

```bash
cd modules/20-self-managed/200-strands-agents/customer-agent
pip install -r requirements.txt
LITELLM_BASE_URL=http://localhost:4000/v1 python agent.py "Where is order ORD-12345?"
```

**Clean up** with `terraform destroy`. Inferentia nodes, NAT gateways and the ALB cost money while they run.

---

## Repository structure

```text
.
├── modules/
│   ├── 20-self-managed/      # 7 labs: vLLM/Qwen, Langfuse, Milvus RAG and memory, MCP, A2A, Neo4j
│   ├── 30-integrated/        # 6 labs: Bedrock, AgentCore Memory/Tools/Evaluations, A2A
│   └── ui/                   # Chainlit chat UI
└── terraform/                # EKS, Inferentia, LiteLLM, data stores, AgentCore, CI image builds
```

---

## What I learned

- **An OpenAI-compatible gateway decouples agents from models.** With LiteLLM in front, moving from a self-hosted 3B model to Bedrock was a one-line `model_id` change.
- **Self-hosted vs managed is a real trade-off.** Running vLLM on Inferentia gives full control over the model and data path, but you also own scaling, upgrades and GPU/Neuron capacity. AgentCore Memory and Tools remove that work.
- **Memory and RAG are different problems.** RAG retrieves from a shared, static catalogue; memory retrieves a single user's recent turns, so it needs per-actor and per-session filtering.
- **Sandbox untrusted actions.** Running generated code and web browsing in AgentCore sandboxes keeps them away from the cluster.
- **Trace first, then evaluate.** Once every tool call is in Langfuse/X-Ray, automated LLM-judge evaluation becomes a configuration step rather than a project.

---

## Author

**Bikash Kushwaha** · [GitHub](https://github.com/bikash9cmd)
