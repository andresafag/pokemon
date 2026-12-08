![Logo](logo.jpeg)

# Pokesearch

![Node.js](https://img.shields.io/badge/Node.js-24-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat&logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?style=flat&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat&logo=terraform&logoColor=white)
![AWS ECS](https://img.shields.io/badge/AWS-ECS%20Fargate-FF9900?style=flat&logo=amazon-aws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat&logo=github-actions&logoColor=white)

Pokesearch is a Node.js web app that lets users look up basic information about any Pokémon. It fetches live data from the [PokéAPI](https://pokeapi.co) and is deployed on AWS ECS Fargate via a fully automated CI/CD pipeline.

< --- IP start --- >
**Experience the application live from 9AM to 5PM Central Eastern Time: → [Demo](http://184.198.137.240:10000)**
< --- IP end --- >

---

## Table of Contents

- [Pokesearch](#pokesearch)
  - [Table of Contents](#table-of-contents)
  - [✨ Key Features](#-key-features)
  - [Tech Stack](#tech-stack)
  - [Architecture](#architecture)
  - [AI Agent \& LLMOps Workflow](#ai-agent--llmops-workflow)
    - [Model routing and prompt optimization](#model-routing-and-prompt-optimization)
    - [Agent workflow](#agent-workflow)
    - [Token cost telemetry](#token-cost-telemetry)
  - [Terraform Infrastructure](#terraform-infrastructure)
  - [Static Asset Offloading \& CDN Edge Acceleration](#static-asset-offloading--cdn-edge-acceleration)
    - [FinOps 💸](#finops-)
      - [Findings before optimization 🚨](#findings-before-optimization-)
      - [Optimization actions ✅](#optimization-actions-)
      - [Result after optimization 📉](#result-after-optimization-)
    - [Terraform workflow diagram](#terraform-workflow-diagram)
  - [CI/CD Pipeline](#cicd-pipeline)
    - [Pipeline Diagram](#pipeline-diagram)
    - [GitHub secrets required](#github-secrets-required)
  - [Why Fargate over ECS Express Mode](#why-fargate-over-ecs-express-mode)
  - [Project Structure](#project-structure)
  - [Usage](#usage)
  - [LLMOps Challenges \& Learnings](#llmops-challenges--learnings)
  - [License](#license)
  - [Footer](#footer)

---

## ✨ Key Features

- **🔍 PokéAPI Data Retrieval** — Fetches and displays live Pokémon statistics and species information directly from the public PokéAPI.
- **🤖 OpenAI Strategic Analysis** — Leverages an integrated OpenAI chatbot module to execute strategic analysis on queried Pokémon.
- **🧠 LLM Routing & Cost Control** — Classifies prompt complexity and routes requests to the cheapest capable model before sending tool calls or final synthesis.
- **📉 Token Optimization** — Estimates prompt size and tracks token usage/cost to reduce unnecessary spend without harming response quality.
- **🛠️ Tool-Calling Agent Workflow** — Uses the OpenAI Responses API with native function calling to fetch factual Pokémon data (stats, moves, abilities, habitat, evolution chains, type charts).
- **📊 Custom Request Telemetry** — Instruments incoming web traffic with metrics tracking total requests, active requests, and route durations.
- **🖼️ Pug View Rendering** — Renders dynamic HTML views using Pug templates with enabled server-side view caching.
- **🐳 Docker and ECS Deployment** — Includes Docker container configurations and Terraform files for automated deployment to AWS ECS Fargate.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 24 |
| Web framework | Express |
| Templating | Pug |
| HTTP client | Axios |
| AI / LLM layer | OpenAI Responses API + function calling |
| Model routing | Prompt complexity classifier + cost-aware model selection |
| Static Asset Storage | Amazon S3 |
| Content Delivery Network | Amazon CloudFront (OAC Secured) |
| Container registry | Amazon ECR |
| Compute | AWS ECS Fargate |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions + OIDC |
| State backend | S3 + DynamoDB |

---

## Architecture

The project uses a **hybrid IaC + CI/CD approach**: Terraform owns the infrastructure shape and GitHub Actions owns the application lifecycle. Neither ever conflicts with the other.
```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                     AWS (us-east-1)                                    │
│                                                                                        │
│  ┌──────────────────────────────────────────────┐     ┌─────────────────────────────┐  │
│  │ Global Content Delivery                      │     │ Private Object Storage      │  │
│  │                                              │     │                             │  │
│  │   ┌───────────────────────────────────────┐  │ OAC │  ┌───────────────────────┐  │  │
│  │   │ CloudFront Global Edge Distribution   │──┼─────┼─►│ S3 Static Asset Bucket│  │  │
│  │   │ (d3fwm73dej81m3.cloudfront.net)       │  │Auth │  │ (pokemon-files-ecs)   │  │  │
│  │   └───────────────────────────────────────┘  │     │  └───────────────────────┘  │  │
│  └──────────────────────┬───────────────────────┘     └─────────────────────────────┘  │
│                         │ (Static CSS / JS)                                            │
│                         ▼                                                              │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐  │
│  │  VPC  10.0.0.0/16                                                                │  │
│  │                                                                                  │  │
│  │  ┌───────────────────────────┐     ┌───────────────────┐                         │  │
│  │  │ Public Subnet A           │     │ Public Subnet B   │                         │  │
│  │  │  10.0.1.0/24              │     │  10.0.2.0/24      │                         │  │
│  │  │                           │     │                   │                         │  │
│  │  │  ┌─────────────────────┐  │     │                   │                         │  │
│  │  │  │ Fargate Container   │  │     │  (failover AZ)    │                         │  │
│  │  │  │ Task :10000         │  │     │                   │                         │  │
│  │  │  └─────────────────────┘  │     │                   │                         │  │
│  │  └─────────────┬─────────────┘     └───────────────────┘                         │  │
│  │                │                                                                 │  │
│  │  ┌─────────────▼──────────────────────────────────────────────────────────────┐  │  │
│  │  │  Security Group: ingress :10000, egress *                                  │  │  │
│  │  └─────────────────────────────────────┬──────────────────────────────────────┘  │  │
│  │                                        │                                         │  │
│  │                           ┌────────────▼─────────┐                               │  │
│  │                           │  Internet Gateway    │                               │  │
│  └───────────────────────────┴────────────┬─────────┴───────────────────────────────┘  │
│                                           │                                            │
│  ┌──────────┐              ┌──────────────▼───────┐           ┌─────────────────┐      │
│  │   ECR    │              │   ECS Cluster        │           │   CloudWatch    │      │
│  │ pokemon  │◄─────────────│  pokemon-cluster     │           │  /ecs/pokemon   │      │
│  │  -app    │              │                      │           │  (30d retention)│      │
│  └──────────┘              └──────────────────────┘           └─────────────────┘      │
│                                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐  │
│  │  IAM & Security                                                                  │  │
│  │  pokemon-ecs-execution-role  (pull images, write logs)                           │  │
│  │  pokemon-ecs-task-role       (app-level AWS API calls)                           │  │
│  │  S3 Bucket Policy            (allow read only via CloudFront OAC Principal)      │  │
│  └──────────────────────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## AI Agent & LLMOps Workflow

This application includes a lightweight **agentic AI workflow** designed for factual Pokémon analysis, cost discipline, and reliable tool execution.

### Model routing and prompt optimization

The backend uses a prompt classifier in `src/chatbot.js` to estimate token count and complexity before calling OpenAI.

- Low or moderate questions default to `gpt-4o-mini` to minimize cost.
- High-complexity prompts such as strategic comparisons or multi-constraint reasoning route to `gpt-4o`.
- Estimated tokens are calculated using a lightweight approximation and surfaced in logs.
- Each request records model choice, routing reason, usage, and projected cost.

### Agent workflow

```text
User prompt
    │
    ▼
Prompt analyzer
    │
    ├── estimate tokens
    ├── detect complexity signal
    ├── score strategic/comparative weight
    └── route to gpt-4o-mini or gpt-4o
    │
    ▼
OpenAI Responses API
    │
    ├── system instructions
    ├── tool definitions
    └── model call with tool_choice=auto
    │
    ▼
Function-calling agent
    ├── pokemonDetails
    ├── getTypeInfo
    ├── getAbilityDetails
    ├── getMoveDetails
    ├── getEvolutionChain
    ├── listPokemonByType
    ├── getLocationAreas
    └── getPokemonHabitat
    │
    ▼
Tool result ingestion
    │
    ▼
Final synthesis
    │
    ▼
Structured response returned to frontend
```

### Token cost telemetry

Each AI interaction logs the following operational data:

- prompt complexity
- estimated token count
- selected model
- cost estimate for input and output tokens
- actual usage from the OpenAI API response

Example log output from the live workflow:

```text
==========================================
AI MODEL ROUTING
==========================================
User prompt: what kind of pokemon is pikachu?
Estimated tokens: 8
Complexity: low
Complexity score: 0
Selected model: gpt-4o-mini
Reason: Simple or moderate factual query suitable for the basic model
==========================================

Executing tool: pokemonDetails

==========================================
TOKEN / COST INFORMATION
==========================================
Model: gpt-4o-mini
Input tokens: 589
Output tokens: 104
Total tokens: 693
Estimated input cost: $ 0.00008835
Estimated output cost: $ 0.0000624
Estimated total cost: $ 0.00015075
==========================================
```

This approach demonstrates practical **LLMOps discipline**: low cost, measurable output, and explicit operational observability rather than undocumented AI magic.

---

## Terraform Infrastructure

All infrastructure is provisioned from `infrastructure/terraform/` using five purpose-built modules. Run once before any deployment.

```
infrastructure/terraform/
├── main.tf           ← Wiring layer: module calls + outputs only
├── provider.tf       ← AWS provider + version constraints
├── backend.tf        ← S3 remote state + DynamoDB lock
└── modules/
    ├── vpc/          ← VPC, subnets, IGW, route tables, security group
    ├── ecr/          ← ECR repository
    ├── iam/          ← ECS execution role + task role
    ├── ecs/          ← ECS cluster, CloudWatch log group, bootstrap task definition
    └── ecs_express_mode/ ← ECS Fargate service (lifecycle ignore_changes)
```

---

## Static Asset Offloading & CDN Edge Acceleration

To optimize network latency and reduce load on the Node.js ECS tasks, static assets (such as CSS stylesheets) are offloaded to an Amazon S3 bucket (`pokemon-files-ecs`) served through Amazon CloudFront.

* **Origin Access Control (OAC):** Direct public access to the S3 origin is disabled. Public retrieval is exclusively authorized via CloudFront using an IAM S3 Bucket Policy configured with a `cloudfront.amazonaws.com` Service Principal condition tied to the CloudFront Distribution ARN.
* **Template Linking:** Pug templates load static dependencies directly from the CloudFront CDN endpoint (`https://d3fwm73dej81m3.cloudfront.net/styles.css`).
* **CI/CD Pipeline Integration:** Static files inside `src/public/` are synchronized directly to the S3 bucket during deployment via single-object AWS CLI sync tasks.

---

### FinOps 💸

To keep the workload cost-efficient without sacrificing reliability, I used Infracost as a FinOps validation layer to review the AWS footprint before and after optimization. This follows a proper cloud cost-governance workflow: identify waste, enforce policy-based guardrails, and right-size resources before they become a recurring operational expense.

I ran:

`infracost inspect --failing`

This surfaced the most impactful issues in the Terraform-defined architecture, including:

- ♻️ ECR lifecycle drift: the repository had no lifecycle policy, which meant stale container images were accumulating and increasing storage costs over time.
- ⚙️ ECS cost optimization: the task definition was flagged by Infracost to use Graviton instances rather than x86-based compute for better cost-performance on Fargate.

#### Findings before optimization 🚨

The initial review showed a monthly cost estimate of about $9, driven primarily by unnecessary image retention and non-optimized compute architecture.

The output flagged these recommendations clearly:

- `ECR - consider using a lifecycle policy`
- `ECS - consider using Graviton instances`

At this stage, the infrastructure was technically functional, but it was not yet aligned with a lean, production-grade cost model.

#### Optimization actions ✅

I applied the following changes:

- Added an ECR lifecycle policy to automatically remove stale images and reduce storage overhead.
- Switched the ECS task definition from x86 to ARM64 / Graviton-compatible architecture to improve price-performance on AWS Fargate.

#### Result after optimization 📉

After these adjustments, the estimated monthly cost dropped from roughly $9 to effectively $3 for the current idle workload profile.

![Previous cost](infrastructure/terraform/previous_cost.png)

After applying the lifecycle policy and the Graviton migration, the cost profile was reduced significantly:

![After cost](infrastructure/terraform/after_cost.png)

This is a good example of practical FinOps in action: the stack remains operationally sound, but the cloud spend is reduced by eliminating waste, improving architecture efficiency, and aligning the workload with AWS’s more cost-effective compute model.

### Terraform workflow diagram

```
Developer
    │
    ▼
terraform init
    │
    ▼
terraform apply
    │
    ├──► module.vpc            → VPC + subnets + IGW + SG
    ├──► module.ecr            → ECR repository
    ├──► module.iam            → execution role + task role
    ├──► module.ecs            → cluster + log group + bootstrap task definition
    └──► module.ecs_express_mode → ECS Fargate service
                                   (lifecycle: ignore task_definition, desired_count)
    │
    ▼
Infrastructure ready — CI/CD takes over from here
```

---

## CI/CD Pipeline

A GitHub Actions workflow automates the build, test, and deployment process for every push to the `master` branch. It utilizes OIDC for secure AWS authentication, eliminating the need for long-lived credentials.

### Pipeline Diagram 

```
Push to master
      │
      ▼
┌─────────────┐
│   Job: Test │
│─────────────│
│ npm ci     │
│ node --check│
│ smoke test │
└──────┬──────┘
       │ pass
       ▼
┌───────────────────────────────────────────┐
│            Job: Build & Deploy            │
│───────────────────────────────────────────│
│                                           │
│  1. Checkout code                         │
│                                           │
│  2. Configure AWS credentials (OIDC)      │
│     GitHub token → assume IAM role        │
│     (no AWS_ACCESS_KEY_ID stored)         │
│                                           │
│  3. Log in to Amazon ECR                  │
│                                           │
│  4. Build & push Docker image             │
│     tag: <commit-sha>  +  :latest         │
│     destination: ECR/pokemon-app          │
│                                           │
│  5. Render task definition                │
│     .aws/task-definition.json             │
│     IMAGE_URI_PLACEHOLDER → real ECR URI  │
│                                           │
│  6. Deploy to ECS                         │
│     register new task definition revision │
│     update pokemon-service                │
│     wait for stability                    │
│                                           │
└───────────────────────────────────────────┘
       │
       ▼
New container running in Fargate ✓
```

### GitHub secrets required

| Secret | Description |
|---|---|
| `AWS_REGION` | e.g. `us-east-1` |
| `GH_ACTIONS_ROLE_ARN` | ARN of the OIDC IAM role |
| `ECR_REPOSITORY` | `pokemon-app` |
| `ECS_CLUSTER` | `pokemon-cluster` |
| `ECS_SERVICE` | `pokemon-service` |

---

## Why Fargate over ECS Express Mode

ECS Express Mode is a simplified console wizard that abstracts away most configuration. It was intentionally **not used** here for several reasons:

- **Not Terraform-manageable** — Express Mode is a console-only experience. There is no `aws_ecs_express_*` Terraform resource, which makes it impossible to version-control or reproduce the infrastructure.
- **No lifecycle control** — the standard `aws_ecs_service` resource supports a `lifecycle { ignore_changes = [...] }` block, which is the critical mechanism that lets Terraform and GitHub Actions coexist without conflicting. Express Mode offers no equivalent.
- **Less observable** — standard Fargate integrates directly with CloudWatch Container Insights, structured log groups, and IAM roles with explicit policies. Express Mode bundles these with less transparency.
- **Production-grade requirements** — this project is built as a portfolio piece demonstrating real-world DevOps practices. Using the full Fargate service resource demonstrates understanding of the underlying primitives rather than relying on a wizard.

---

## Project Structure

```
pokemon/
├── .aws/
│   └── task-definition.json     ← ECS task definition template (CI/CD renders this)
├── .github/
│   └── workflows/
│       └── ci-deploy.yml        ← GitHub Actions pipeline
├── infrastructure/
│   └── terraform/               ← All IaC lives here
│       ├── main.tf
│       ├── provider.tf
│       ├── backend.tf
│       └── modules/
│           ├── vpc/
│           ├── ecr/
│           ├── iam/
│           ├── ecs/
│           └── ecs_express_mode/
├── src/
│   ├── public/
│   │   ├── axi.js               ← Axios HTTP client (browser-side API calls)
│   │   └── styles.css
│   ├── views/
│   │   └── index.pug            ← Pug template
│   ├── server.js                ← Express server
│   └── package.json
├── Dockerfile
├── .gitignore
└── README.md
```


## Usage 

Once the application is running, you can access it via your web browser.

1.  **Open your browser** and navigate to [Demo](http://184.198.137.240:10000) from 9AM to 5PM Central Eastern Time
2.  **Search for a Pokémon:** Enter a Pokémon's name in the search bar and press Enter.
3.  **View Details:** A modal will display detailed information about the Pokémon.
4.  **Navigate Pages:** Use the pagination buttons to browse through different pages of Pokémon.

---

## LLMOps Challenges & Learnings

This AI layer was not just a feature add — it was a real operational engineering problem. The project forced me to work through several production-oriented challenges that are directly relevant to real LLM engineering work:

- **Model mismatch and access issues** — I initially hit invalid model names and access errors (`deepseek-chat` not available through the configured OpenAI project), which taught me the importance of validating the exact model catalog exposure before building an agent loop.
- **API contract mismatches** — The OpenAI tool-calling flow changed between legacy chat-completions and the Responses API. The biggest technical issue was ensuring the tool call schema and follow-up `function_call_output` payload matched the API contract exactly.
- **Tool orchestration reliability** — The agent had to safely call multiple functions, manage argument parsing, and ensure the output was returned in a clean, structured format instead of raw API payloads.
- **Model routing trade-offs** — A naive implementation would route every request to a premium model, which increases cost and reduces efficiency. The router solves this by balancing task complexity with budget-conscious routing.
- **Token and cost observability** — Without explicit token telemetry, AI projects can become opaque and unexpectedly expensive. The cost logging in this project makes the AI layer auditable and operationally manageable.
- **Structured final response design** — The application needed a final answer that could be safely consumed by the frontend without exposing noisy model internals or invalid JSON structures.

These challenges map directly to the kind of work done in LLMOps roles: production reliability, model governance, latency/cost tuning, and operational observability.

---

## License 

This project is not currently under a specified license. Please refer to the repository for details.

---

## Footer

© 2023 [andresafag/pokemon](https://github.com/andresafag/pokemon) | Developed by [andresafag](https://github.com/andresafag/pokemon)

