# 🤖 Autonomous AI Operations Assistant

An intelligent multi-agent system that autonomously plans, executes, and validates tasks using AI. Built with Agno for agent orchestration, Mem0 for persistent memory, and ChromaDB for knowledge retrieval.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [System Flow](#system-flow)
- [Modules Deep Dive](#modules-deep-dive)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [API Reference](#api-reference)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

---

## Overview

The Autonomous AI Operations Assistant is an agentic backend system designed to handle complex tasks through intelligent planning, execution, and self-validation. Instead of simple prompt-response interactions, this system breaks down goals into actionable steps, uses tools to gather information, validates its own outputs, and learns from past interactions.

---

## 🎯 Project Philosophy: Hybrid Approach

> **Build the Research Agent as the core (generic, better for demos), but use a real business as the first "client" case study with domain-specific RAG content.**

This project follows a **dual-purpose architecture**:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                        AUTONOMOUS RESEARCH AGENT                            │
│                            (Generic Core)                                   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  • Web search for any topic                                         │   │
│   │  • Compare and analyze information                                  │   │
│   │  • Generate reports and recommendations                             │   │
│   │  • Self-validate outputs                                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                    ┌───────────────┴───────────────┐                        │
│                    ▼                               ▼                        │
│   ┌─────────────────────────────┐   ┌─────────────────────────────┐        │
│   │      CLIENT DEMOS           │   │    CASE STUDY: SHAWARMA     │        │
│   │      (Generic RAG)          │   │    BUSINESS (Domain RAG)    │        │
│   │                             │   │                             │        │
│   │  • AI services proposals    │   │  • 3 outlet operations      │        │
│   │  • Market research          │   │  • Menu & pricing strategy  │        │
│   │  • Competitor analysis      │   │  • Sales & inventory data   │        │
│   │  • Technology comparisons   │   │  • Customer segments        │        │
│   └─────────────────────────────┘   └─────────────────────────────┘        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Why This Approach?

| Benefit | For Client Demos | For Business Case Study |
|---------|------------------|-------------------------|
| **Reusability** | Same agent works for any client | Proves it works in production |
| **Credibility** | Show generic capabilities | Show real-world results |
| **Learning** | Iterate on core features | Test with real data |
| **Portfolio** | Impress potential clients | Document actual ROI |

### Two Modes of Operation

**Mode 1: Generic Research Agent (Client Demos)**
```
Goal: "Research CRM tools for small businesses"
RAG:  Empty or generic knowledge base
Flow: Web search → Compare → Recommend
```

**Mode 2: Domain-Specific Agent (Business Case Study)**
```
Goal: "Which outlet needs a menu refresh based on sales?"
RAG:  Loaded with outlet data, menus, sales history, SOPs
Flow: Query RAG → Analyze internal data → Web search for trends → Recommend
```

---

### What Makes It Different?

| Traditional Chatbot | This Agentic System |
|---------------------|---------------------|
| Single prompt → Single response | Goal → Plan → Execute → Validate → Response |
| No memory between sessions | Persistent memory with Mem0 |
| No tool usage | Web search, calculators, custom APIs |
| No self-correction | Critic agent validates and triggers replanning |
| Generic responses | RAG-powered domain-specific knowledge |

---

## Key Features

- **🧠 Multi-Agent Architecture**: Specialized agents (Planner, Executor, Critic) collaborate to solve complex problems
- **🔧 Tool Integration**: Built-in web search, calculators, and extensible custom tools
- **💾 Persistent Memory**: Mem0-powered memory that remembers user context across sessions
- **📚 RAG Knowledge Base**: Domain-specific knowledge retrieval using ChromaDB
- **🛡️ Guardrails**: Input validation, loop limits, and safety controls
- **🔄 Self-Correction**: Critic agent validates outputs and triggers replanning when needed
- **🆓 Fully Free Stack**: Uses Gemini (free), DuckDuckGo (free), and local databases

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│                   (Web Dashboard / API)                          │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API LAYER                                 │
│                    (FastAPI Backend)                             │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   ORCHESTRATION LAYER                            │
│                      (Agno Team)                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   PLANNER   │  │  EXECUTOR   │  │   CRITIC    │              │
│  │    Agent    │──│    Agent    │──│    Agent    │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
┌───────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│       TOOLS       │ │     MEMORY      │ │       RAG       │
│  • DuckDuckGo     │ │     (Mem0)      │ │   (ChromaDB)    │
│  • Calculator     │ │                 │ │                 │
│  • Custom APIs    │ │  • User Context │ │  • Knowledge    │
│  • File Tools     │ │  • Task History │ │  • Documents    │
└───────────────────┘ └─────────────────┘ └─────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      GUARDRAILS LAYER                            │
│           (Input Validation • Loop Limits • Safety)              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     RESPONSE TO CLIENT                           │
└─────────────────────────────────────────────────────────────────┘
```

### Agent Interaction Flow

```
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│    ┌──────────┐         ┌──────────┐         ┌──────────┐               │
│    │ PLANNER  │────────▶│ EXECUTOR │────────▶│  CRITIC  │               │
│    └──────────┘         └──────────┘         └──────────┘               │
│         │                    │                    │                      │
│         │                    │                    │                      │
│         ▼                    ▼                    ▼                      │
│    ┌──────────┐         ┌──────────┐         ┌──────────┐               │
│    │  Break   │         │  Run     │         │ Validate │               │
│    │  goal    │         │  tools   │         │  output  │               │
│    │  into    │         │  + RAG   │         │  quality │               │
│    │  steps   │         │  queries │         │          │               │
│    └──────────┘         └──────────┘         └──────────┘               │
│                                                   │                      │
│                                                   ▼                      │
│                                            ┌─────────────┐               │
│                                            │   PASS?     │               │
│                                            └─────────────┘               │
│                                              │         │                 │
│                              ┌───────────────┘         └────────────┐    │
│                              ▼                                      ▼    │
│                        ┌──────────┐                          ┌──────────┐│
│                        │   YES    │                          │    NO    ││
│                        │  Return  │                          │  Replan  ││
│                        │  Result  │                          │  (Loop)  ││
│                        └──────────┘                          └──────────┘│
│                                                                   │      │
│                              ▲                                    │      │
│                              └────────────────────────────────────┘      │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Purpose | Cost |
|-------|------------|---------|------|
| **Agent Framework** | [Agno](https://github.com/agno-agi/agno) | Multi-agent orchestration | Free |
| **LLM** | [Gemini](https://ai.google.dev/) | Language model for reasoning | Free |
| **Memory** | [Mem0](https://mem0.ai/) | Persistent contextual memory | Free (local) |
| **Vector Database** | [ChromaDB](https://www.trychroma.com/) | RAG knowledge storage | Free |
| **Backend** | [FastAPI](https://fastapi.tiangolo.com/) | REST API server | Free |
| **Frontend** | [Next.js](https://nextjs.org/) | Web dashboard | Free |
| **Search Tool** | DuckDuckGo | Web search (no API key) | Free |
| **Validation** | [Pydantic](https://pydantic.dev/) | Input/output validation | Free |

---

## 📋 Task Execution Examples

This section demonstrates how the agent executes tasks in both **Generic Mode** (client demos) and **Business-Specific Mode** (case study).

---

### 🔷 GENERIC MODE: Client Demo Examples

#### Example Task 1: "Research AI adoption in Indian retail and create a client proposal"

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TASK EXECUTION: GENERIC RESEARCH                         │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT
━━━━━
Goal: "Research AI adoption in Indian retail and create a client proposal"
User: SilverFern Digital (AI services company)
RAG:  Generic templates, past proposals (optional)

STEP 1: GUARDRAILS CHECK
━━━━━━━━━━━━━━━━━━━━━━━━
✓ Input validated
✓ No prohibited content
✓ Loop counter initialized (max: 5)

STEP 2: MEMORY LOOKUP (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Retrieved:
  • "User works with SilverFern Digital"
  • "Past proposals used formal tone"
  • "Client prefers data-backed recommendations"

STEP 3: PLANNER AGENT
━━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────┐
│ PLAN GENERATED:                                             │
│                                                             │
│ 1. Search: "AI adoption retail India 2024 statistics"       │
│ 2. Search: "AI use cases retail industry"                   │
│ 3. Search: "retail AI implementation challenges India"      │
│ 4. RAG: Retrieve proposal template (if available)           │
│ 5. Synthesize findings into key insights                    │
│ 6. Generate proposal with recommendations                   │
│ 7. Add relevant statistics and sources                      │
└─────────────────────────────────────────────────────────────┘

STEP 4: EXECUTOR AGENT
━━━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────┐
│ EXECUTION LOG:                                              │
│                                                             │
│ [Tool: DuckDuckGo] "AI adoption retail India 2024"          │
│ → Found: 67% of Indian retailers exploring AI (Nasscom)     │
│ → Found: $8.4B market size by 2025 (Statista)               │
│                                                             │
│ [Tool: DuckDuckGo] "AI use cases retail"                    │
│ → Found: Inventory prediction, personalization, chatbots    │
│ → Found: Case study - BigBasket using demand forecasting    │
│                                                             │
│ [Tool: DuckDuckGo] "AI challenges retail India"             │
│ → Found: Data quality, integration costs, skill gaps        │
│                                                             │
│ [Tool: ChromaDB] "proposal template"                        │
│ → Retrieved: Standard proposal structure                    │
│                                                             │
│ [Synthesis] Combining findings into proposal format...      │
└─────────────────────────────────────────────────────────────┘

STEP 5: CRITIC AGENT
━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────┐
│ VALIDATION:                                                 │
│                                                             │
│ ✓ Statistics cited with sources                             │
│ ✓ Use cases are relevant and current                        │
│ ✓ Challenges addressed with solutions                       │
│ ✓ Proposal follows professional structure                   │
│ ✓ Actionable recommendations included                       │
│                                                             │
│ VERDICT: PASS                                               │
└─────────────────────────────────────────────────────────────┘

STEP 6: MEMORY UPDATE (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Stored:
  • "Generated AI retail proposal for India market"
  • "Key stat used: 67% retailers exploring AI"

OUTPUT
━━━━━━
{
  "proposal": {
    "title": "AI Solutions for Indian Retail",
    "sections": ["Market Overview", "Use Cases", "Our Approach", "ROI"],
    "key_stats": ["67% adoption interest", "$8.4B market"],
    "recommendations": ["Start with inventory AI", "Phase 2: Chatbots"]
  },
  "sources": ["Nasscom Report 2024", "Statista", "TechCrunch"],
  "iterations": 1,
  "tools_used": ["duckduckgo_search", "chromadb_query"]
}
```

#### Example Task 2: "Compare top 5 CRM tools for small businesses"

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TASK EXECUTION: COMPARISON RESEARCH                      │
└─────────────────────────────────────────────────────────────────────────────┘

PLANNER OUTPUT:
1. Search for "best CRM small business 2024"
2. Search for pricing of top 5 (HubSpot, Zoho, Salesforce, Pipedrive, Freshsales)
3. Search for user reviews and ratings
4. Create comparison matrix
5. Generate recommendation based on criteria

EXECUTOR ACTIONS:
┌──────────────────────────────────────────────────────────────────────────┐
│ Tool Call          │ Query                      │ Result                 │
├──────────────────────────────────────────────────────────────────────────┤
│ DuckDuckGo         │ "best CRM small business"  │ Top 5 list + features  │
│ DuckDuckGo         │ "HubSpot CRM pricing"      │ Free tier, $45/mo paid │
│ DuckDuckGo         │ "Zoho CRM pricing"         │ $14/user/month         │
│ DuckDuckGo         │ "CRM comparison reviews"   │ G2, Capterra ratings   │
│ Calculator         │ Cost for 5 users/year      │ Matrix generated       │
└──────────────────────────────────────────────────────────────────────────┘

CRITIC VALIDATION:
✓ All 5 CRMs covered
✓ Pricing is current (2024)
✓ Pros/cons balanced
✗ Missing: Integration capabilities → REPLAN

ITERATION 2:
Executor adds integration info via additional search

FINAL OUTPUT:
• Comparison table with 5 CRMs
• Pricing breakdown
• Recommendation: "Zoho for budget, HubSpot for growth"
```

---

### 🔶 BUSINESS-SPECIFIC MODE: Shawarma Case Study Examples

#### Example Task 1: "Analyze which outlet needs a menu refresh based on sales"

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               TASK EXECUTION: BUSINESS-SPECIFIC ANALYSIS                    │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT
━━━━━
Goal: "Analyze which outlet needs a menu refresh based on sales"
User: Tushar (Business Owner)
RAG:  Loaded with outlet data, menus, 6-month sales history

STEP 1: MEMORY LOOKUP (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Retrieved:
  • "User runs 3 outlets: Garden (premium), Garden Entrance (mid), Hostel (budget)"
  • "Garden targets professionals, Hostel targets students"
  • "Last analysis: Garden had declining lunch sales"

STEP 2: PLANNER AGENT
━━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────┐
│ PLAN GENERATED:                                             │
│                                                             │
│ 1. RAG: Get sales data for all 3 outlets (last 6 months)    │
│ 2. RAG: Get current menu for each outlet                    │
│ 3. Calculate: Month-over-month growth rate per outlet       │
│ 4. Calculate: Top/bottom performing items per outlet        │
│ 5. Search: "food trends college students India 2024"        │
│ 6. Correlate: Declining items vs market trends              │
│ 7. Recommend: Which outlet + specific menu changes          │
└─────────────────────────────────────────────────────────────┘

STEP 3: EXECUTOR AGENT
━━━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────────────────────┐
│ EXECUTION LOG:                                                              │
│                                                                             │
│ [Tool: ChromaDB] "sales data Garden outlet 6 months"                        │
│ → Retrieved: Monthly sales ₹2.1L → ₹1.8L (declining)                        │
│ → Top items: Chicken Shawarma, Falafel Wrap                                 │
│ → Declining: Veg Shawarma (-23%), Hummus Plate (-31%)                       │
│                                                                             │
│ [Tool: ChromaDB] "sales data Hostel outlet 6 months"                        │
│ → Retrieved: Monthly sales ₹1.4L → ₹1.6L (growing)                          │
│ → Top items: Regular Shawarma, Combo Meal                                   │
│ → All items stable or growing                                               │
│                                                                             │
│ [Tool: ChromaDB] "sales data Garden Entrance outlet"                        │
│ → Retrieved: Monthly sales ₹1.7L → ₹1.7L (flat)                             │
│ → Mixed performance across items                                            │
│                                                                             │
│ [Tool: Calculator] "growth rate calculation"                                │
│ → Garden: -14.3%                                                            │
│ → Hostel: +14.3%                                                            │
│ → Garden Entrance: 0%                                                       │
│                                                                             │
│ [Tool: DuckDuckGo] "food trends college India 2024"                         │
│ → Found: Korean food trending, healthy bowls popular                        │
│ → Found: Late-night snack demand increasing                                 │
│                                                                             │
│ [Tool: ChromaDB] "Garden outlet customer segment"                           │
│ → Retrieved: Professionals aged 25-40, health-conscious                     │
│                                                                             │
│ [Analysis] Correlating decline with trends...                               │
│ → Veg options declining at Garden                                           │
│ → Health-conscious segment wants more variety                               │
│ → Competitors added grain bowls and salads                                  │
└─────────────────────────────────────────────────────────────────────────────┘

STEP 4: CRITIC AGENT
━━━━━━━━━━━━━━━━━━━━
┌─────────────────────────────────────────────────────────────┐
│ VALIDATION:                                                 │
│                                                             │
│ ✓ All 3 outlets analyzed                                    │
│ ✓ Data-backed conclusions (actual sales numbers)            │
│ ✓ External trends considered                                │
│ ✓ Customer segment aligned with recommendations             │
│ ✓ Specific actionable items suggested                       │
│                                                             │
│ VERDICT: PASS                                               │
└─────────────────────────────────────────────────────────────┘

STEP 5: MEMORY UPDATE (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Stored:
  • "Garden outlet identified for menu refresh - Jan 2025"
  • "Veg options underperforming at premium outlet"
  • "Recommended: Add grain bowls and healthy wraps"

OUTPUT
━━━━━━
{
  "recommendation": "Garden Outlet needs menu refresh",
  "analysis": {
    "garden": {
      "trend": "declining (-14.3%)",
      "problem_items": ["Veg Shawarma", "Hummus Plate"],
      "reason": "Health-conscious customers want more variety"
    },
    "hostel": {
      "trend": "growing (+14.3%)",
      "status": "No changes needed"
    },
    "garden_entrance": {
      "trend": "flat (0%)",
      "status": "Monitor for 1 more month"
    }
  },
  "action_items": [
    "Add Mediterranean Grain Bowl at Garden (₹150)",
    "Add Grilled Chicken Salad Wrap at Garden (₹130)",
    "Phase out Hummus Plate, replace with Mezze Sampler",
    "Test new items for 4 weeks before full rollout"
  ],
  "sources": ["Internal sales data", "Market trend analysis"],
  "iterations": 1
}
```

#### Example Task 2: "Suggest pricing for new chicken wrap considering all outlets"

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               TASK EXECUTION: PRICING STRATEGY                              │
└─────────────────────────────────────────────────────────────────────────────┘

PLANNER OUTPUT:
1. RAG: Get current pricing structure for all outlets
2. RAG: Get cost data for chicken items
3. RAG: Get customer segment info per outlet
4. Search: "chicken wrap pricing QSR India"
5. Calculate: Cost + margin for each outlet tier
6. Recommend: Differentiated pricing strategy

EXECUTOR ACTIONS:
┌──────────────────────────────────────────────────────────────────────────────┐
│ Step │ Tool        │ Query/Action                    │ Result               │
├──────────────────────────────────────────────────────────────────────────────┤
│ 1    │ ChromaDB    │ "pricing structure outlets"     │ Garden: Premium      │
│      │             │                                 │ Hostel: Budget       │
│      │             │                                 │ Entrance: Mid-tier   │
├──────────────────────────────────────────────────────────────────────────────┤
│ 2    │ ChromaDB    │ "chicken wrap cost ingredients" │ Base cost: ₹45       │
├──────────────────────────────────────────────────────────────────────────────┤
│ 3    │ ChromaDB    │ "customer willingness to pay"   │ Students: ₹80-100    │
│      │             │                                 │ Professionals: ₹150+ │
├──────────────────────────────────────────────────────────────────────────────┤
│ 4    │ DuckDuckGo  │ "chicken wrap price India QSR"  │ Market: ₹99-₹180     │
├──────────────────────────────────────────────────────────────────────────────┤
│ 5    │ Calculator  │ Margin calculation              │ See below            │
└──────────────────────────────────────────────────────────────────────────────┘

PRICING CALCULATION:
┌─────────────────────────────────────────────────────────────────────────────┐
│ Outlet          │ Base Cost │ Target Margin │ Suggested Price │ Competitor │
├─────────────────────────────────────────────────────────────────────────────┤
│ Garden          │ ₹45       │ 70%           │ ₹149            │ ₹160-180   │
│ Garden Entrance │ ₹45       │ 60%           │ ₹119            │ ₹120-140   │
│ Hostel          │ ₹45       │ 50%           │ ₹89             │ ₹80-100    │
└─────────────────────────────────────────────────────────────────────────────┘

CRITIC VALIDATION:
✓ All outlets covered
✓ Margins are sustainable
✓ Prices align with customer segments
✓ Competitive positioning considered
✓ No cannibalization risk (sufficient price gaps)

VERDICT: PASS

FINAL OUTPUT:
{
  "pricing_strategy": {
    "garden": {"price": 149, "margin": "70%", "positioning": "Premium quality"},
    "garden_entrance": {"price": 119, "margin": "60%", "positioning": "Value"},
    "hostel": {"price": 89, "margin": "50%", "positioning": "Student-friendly"}
  },
  "rationale": "₹30 gap between tiers prevents cannibalization",
  "recommendation": "Launch at Hostel first to test demand"
}
```

---

### 🔄 Comparison: Generic vs Business-Specific Execution

| Aspect | Generic Mode | Business-Specific Mode |
|--------|--------------|------------------------|
| **Primary Data Source** | Web Search (DuckDuckGo) | RAG (ChromaDB) + Web Search |
| **Memory Usage** | Light (user preferences) | Heavy (business context, history) |
| **Personalization** | Low | High |
| **Tool Priority** | Search → Analyze → Report | RAG → Calculate → Search → Report |
| **Validation Focus** | Accuracy, sources | Relevance to business, actionability |
| **Output Style** | General recommendations | Specific action items with numbers |

---

### 🧠 How RAG Content Differs

**Generic Knowledge Base:**
```
knowledge_base/
├── templates/
│   ├── proposal_template.md
│   ├── comparison_template.md
│   └── report_template.md
└── general/
    └── industry_overviews.md
```

**Business-Specific Knowledge Base (Shawarma Case Study):**
```
knowledge_base/
├── outlets/
│   ├── garden_profile.md          # Premium outlet details
│   ├── garden_entrance_profile.md # Mid-tier outlet details
│   └── hostel_profile.md          # Budget outlet details
├── operations/
│   ├── menu_items.md              # All items with costs
│   ├── pricing_strategy.md        # Current pricing logic
│   ├── sops.md                    # Standard procedures
│   └── suppliers.md               # Vendor information
├── analytics/
│   ├── sales_history.csv          # 6-month sales data
│   ├── customer_segments.md       # Target audience per outlet
│   └── competitor_analysis.md     # Local competition
└── templates/
    └── business_report.md         # Internal report format
```

---

### Complete Request Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           COMPLETE SYSTEM FLOW                               │
└─────────────────────────────────────────────────────────────────────────────┘

Step 1: USER INPUT
━━━━━━━━━━━━━━━━━━
User submits goal: "Research AI trends in food delivery and suggest 
                    strategies for my shawarma business"
                            │
                            ▼
Step 2: GUARDRAILS (Input Validation)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Validate input format
• Check for prohibited content
• Sanitize user input
• Initialize loop counter (max_iterations = 5)
                            │
                            ▼
Step 3: MEMORY RETRIEVAL (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Fetch user context: "User runs 3 shawarma outlets near college"
• Fetch past interactions: "Previously asked about pricing strategies"
• Inject context into agent prompts
                            │
                            ▼
Step 4: PLANNER AGENT
━━━━━━━━━━━━━━━━━━━━━
Input: Goal + User Context
Output: Task breakdown

┌─────────────────────────────────────────────┐
│ PLAN GENERATED:                             │
│ 1. Search for AI trends in food delivery    │
│ 2. Search for food delivery market India    │
│ 3. Retrieve business context from RAG       │
│ 4. Analyze trends relevant to shawarma      │
│ 5. Generate actionable strategies           │
└─────────────────────────────────────────────┘
                            │
                            ▼
Step 5: EXECUTOR AGENT
━━━━━━━━━━━━━━━━━━━━━━
Executes each step using tools:

┌─────────────────────────────────────────────────────────────────┐
│ Step 1: tool_call(DuckDuckGo, "AI trends food delivery 2024")  │
│         → Results: [article1, article2, article3]               │
│                                                                 │
│ Step 2: tool_call(DuckDuckGo, "food delivery market India")    │
│         → Results: [report1, stats1]                            │
│                                                                 │
│ Step 3: tool_call(ChromaDB, "shawarma business strategy")      │
│         → Results: [past_analysis, menu_data, sales_data]       │
│                                                                 │
│ Step 4: Analyze and correlate findings                          │
│                                                                 │
│ Step 5: Generate strategy recommendations                       │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
Step 6: CRITIC AGENT
━━━━━━━━━━━━━━━━━━━━
Validates executor output:

┌─────────────────────────────────────────────┐
│ VALIDATION CHECKS:                          │
│ ✓ Are sources cited?                        │
│ ✓ Is advice actionable?                     │
│ ✓ Is it relevant to user's business?        │
│ ✓ Are there factual inconsistencies?        │
│ ✓ Is the response complete?                 │
└─────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    ▼               ▼
              ┌─────────┐     ┌─────────┐
              │  PASS   │     │  FAIL   │
              └─────────┘     └─────────┘
                    │               │
                    │               ▼
                    │         ┌─────────────────────┐
                    │         │ Feedback to Planner │
                    │         │ "Need more specific │
                    │         │  pricing data"      │
                    │         └─────────────────────┘
                    │               │
                    │               ▼
                    │         [Loop back to Step 4]
                    │         (if iterations < max)
                    │
                    ▼
Step 7: MEMORY UPDATE (Mem0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Store: "User researched AI trends for food business"
• Store: "Suggested strategies: [summary]"
• Update user context for future sessions
                            │
                            ▼
Step 8: RESPONSE
━━━━━━━━━━━━━━━━
Return structured response to client with:
• Executive summary
• Detailed findings
• Actionable recommendations
• Sources cited
```

---

## Modules Deep Dive

### 1. Orchestrator (Agno Team)

The orchestrator controls the flow between agents using Agno's Team functionality.

```python
from agno.agent import Agent
from agno.team import Team
from agno.models.google import Gemini

# Initialize the team with coordination mode
team = Team(
    name="Research Team",
    agents=[planner_agent, executor_agent, critic_agent],
    mode="coordinate",  # Agents work in sequence
    model=Gemini(id="gemini-2.0-flash"),
    instructions=[
        "Break down complex goals into steps",
        "Validate all outputs before returning",
        "Use tools when factual data is needed"
    ]
)
```

**Team Modes:**
| Mode | Behavior |
|------|----------|
| `coordinate` | Sequential execution (Planner → Executor → Critic) |
| `route` | Dynamically route to best agent for subtask |
| `collaborate` | Agents discuss and reach consensus |

---

### 2. Agents

#### Planner Agent
Breaks down user goals into executable steps.

```python
planner_agent = Agent(
    name="Planner",
    role="Strategic task decomposition",
    model=Gemini(id="gemini-2.0-flash"),
    instructions=[
        "Analyze the user's goal thoroughly",
        "Break it into 3-7 concrete steps",
        "Identify what tools/data each step needs",
        "Consider user context from memory",
        "Output a numbered action plan"
    ]
)
```

**Example Output:**
```
Goal: "Compare pricing strategies of competitors"

Plan:
1. Search for competitor pricing data (Tool: DuckDuckGo)
2. Retrieve our current pricing from knowledge base (Tool: ChromaDB)
3. Create comparison matrix (Tool: Calculator for margins)
4. Analyze gaps and opportunities
5. Generate recommendations with rationale
```

#### Executor Agent
Executes the plan using available tools.

```python
from agno.tools.duckduckgo import DuckDuckGoTools
from agno.tools.calculator import CalculatorTools

executor_agent = Agent(
    name="Executor",
    role="Task execution with tools",
    model=Gemini(id="gemini-2.0-flash"),
    tools=[
        DuckDuckGoTools(),
        CalculatorTools(),
        # Custom tools can be added here
    ],
    instructions=[
        "Execute each step from the plan",
        "Use appropriate tools for data gathering",
        "Query knowledge base for domain context",
        "Document sources for all facts",
        "Compile findings into structured output"
    ]
)
```

#### Critic Agent
Validates output quality and completeness.

```python
critic_agent = Agent(
    name="Critic",
    role="Quality assurance and validation",
    model=Gemini(id="gemini-2.0-flash"),
    instructions=[
        "Review the executor's output critically",
        "Check: Is it complete? Accurate? Actionable?",
        "Verify sources are cited",
        "Check relevance to user's specific context",
        "Return PASS with final output OR FAIL with specific feedback"
    ]
)
```

**Critic Decision Matrix:**
| Check | Pass Criteria | Fail Action |
|-------|---------------|-------------|
| Completeness | All plan steps addressed | Request missing steps |
| Accuracy | Sources cited, facts verified | Flag unsupported claims |
| Relevance | Addresses user's specific context | Request personalization |
| Actionability | Clear next steps provided | Request concrete actions |

---

### 3. Tools

Built-in tools available through Agno:

```python
from agno.tools.duckduckgo import DuckDuckGoTools  # Web search
from agno.tools.calculator import CalculatorTools   # Math operations
from agno.tools.file import FileTools               # File read/write
from agno.tools.python import PythonTools           # Code execution
```

**Custom Tool Example:**

```python
from agno.tools import tool

@tool(name="get_sales_data")
def get_sales_data(outlet: str, period: str) -> dict:
    """Fetch sales data for a specific outlet and time period."""
    # Your custom logic here
    return {
        "outlet": outlet,
        "period": period,
        "revenue": 150000,
        "orders": 1200
    }

# Add to executor
executor_agent = Agent(
    tools=[DuckDuckGoTools(), get_sales_data],
    ...
)
```

---

### 4. Memory (Mem0)

Persistent memory that maintains context across sessions.

```python
from mem0 import Memory

# Initialize memory
memory = Memory()

# Store user context
memory.add(
    messages=[
        {"role": "user", "content": "I run 3 shawarma outlets"},
        {"role": "assistant", "content": "Noted your business context"}
    ],
    user_id="user_123"
)

# Retrieve relevant memories
results = memory.search(
    query="What business does the user run?",
    user_id="user_123"
)

# Output: [{"memory": "User runs 3 shawarma outlets", "score": 0.95}]
```

**Memory Types:**
| Type | Purpose | Example |
|------|---------|---------|
| User Context | Who the user is | "Runs food business in India" |
| Task History | Past interactions | "Previously researched pricing" |
| Preferences | How user likes responses | "Prefers detailed analysis" |

---

### 5. RAG (ChromaDB)

Knowledge base for domain-specific information.

```python
import chromadb
from chromadb.utils import embedding_functions

# Initialize ChromaDB
client = chromadb.PersistentClient(path="./knowledge_base")
embedding_fn = embedding_functions.DefaultEmbeddingFunction()

# Create collection
collection = client.get_or_create_collection(
    name="business_knowledge",
    embedding_function=embedding_fn
)

# Add documents
collection.add(
    documents=[
        "Garden outlet serves premium dine-in customers",
        "Hostel outlet focuses on late-night student crowd",
        "Current shawarma pricing: Regular ₹80, Large ₹120"
    ],
    ids=["doc1", "doc2", "doc3"],
    metadatas=[
        {"type": "outlet", "name": "garden"},
        {"type": "outlet", "name": "hostel"},
        {"type": "pricing", "category": "shawarma"}
    ]
)

# Query
results = collection.query(
    query_texts=["What is the pricing strategy?"],
    n_results=3
)
```

**Knowledge Base Structure:**
```
knowledge_base/
├── business/
│   ├── outlets.md           # Outlet descriptions
│   ├── pricing.md           # Current pricing
│   ├── menu.md              # Menu items
│   └── competitors.md       # Competitor analysis
├── operations/
│   ├── sops.md              # Standard procedures
│   ├── inventory.md         # Stock management
│   └── staff.md             # Employee guidelines
└── analytics/
    ├── sales_history.csv    # Historical sales
    └── customer_feedback.md # Reviews summary
```

---

### 6. Guardrails

Safety and validation layer.

```python
from pydantic import BaseModel, Field, validator

class UserInput(BaseModel):
    goal: str = Field(..., min_length=10, max_length=1000)
    user_id: str
    
    @validator('goal')
    def validate_goal(cls, v):
        prohibited = ['hack', 'exploit', 'illegal']
        if any(word in v.lower() for word in prohibited):
            raise ValueError('Prohibited content detected')
        return v

class GuardrailConfig:
    MAX_ITERATIONS = 5          # Prevent infinite loops
    MAX_TOOL_CALLS = 20         # Limit tool usage
    TIMEOUT_SECONDS = 300       # 5 minute timeout
    ALLOWED_TOOLS = [           # Whitelist tools
        'duckduckgo_search',
        'calculator',
        'knowledge_base_query'
    ]
```

**Guardrail Checks:**
```
┌─────────────────────────────────────────────┐
│              GUARDRAIL LAYER                │
├─────────────────────────────────────────────┤
│ ✓ Input Validation (Pydantic)               │
│ ✓ Content Filtering (prohibited terms)      │
│ ✓ Loop Limit (max 5 iterations)             │
│ ✓ Tool Whitelist (only approved tools)      │
│ ✓ Timeout (5 min max execution)             │
│ ✓ Output Sanitization (PII removal)         │
└─────────────────────────────────────────────┘
```

---

## Project Structure

```
autonomous-agent/
│
├── app/
│   ├── __init__.py
│   ├── main.py                    # FastAPI entry point
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes.py              # API endpoints
│   │   └── schemas.py             # Request/Response models
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── planner.py             # Planner agent definition
│   │   ├── executor.py            # Executor agent definition
│   │   ├── critic.py              # Critic agent definition
│   │   └── team.py                # Agno Team orchestration
│   │
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── search.py              # Search tool wrapper
│   │   ├── calculator.py          # Calculator tool
│   │   └── custom_tools.py        # Business-specific tools
│   │
│   ├── memory/
│   │   ├── __init__.py
│   │   └── mem0_client.py         # Mem0 integration
│   │
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── chroma_client.py       # ChromaDB integration
│   │   └── embeddings.py          # Embedding utilities
│   │
│   └── guardrails/
│       ├── __init__.py
│       ├── validators.py          # Input validation
│       └── safety.py              # Safety checks
│
├── knowledge_base/
│   ├── business/
│   │   └── *.md                   # Business documents
│   └── operations/
│       └── *.md                   # Operational docs
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   └── lib/
│   ├── package.json
│   └── next.config.js
│
├── tests/
│   ├── test_agents.py
│   ├── test_tools.py
│   └── test_api.py
│
├── .env.example
├── requirements.txt
├── docker-compose.yml
└── README.md
```

---

## Installation

### Prerequisites

- Python 3.10+
- Node.js 18+ (for frontend)
- Git

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/autonomous-agent.git
cd autonomous-agent
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Environment Variables

```bash
cp .env.example .env
```

Edit `.env`:
```env
GOOGLE_API_KEY=your_gemini_api_key
MEM0_API_KEY=optional_for_cloud_mem0
ENVIRONMENT=development
```

### Step 5: Initialize Knowledge Base

```bash
python scripts/init_knowledge_base.py
```

### Step 6: Run Backend

```bash
uvicorn app.main:app --reload --port 8000
```

### Step 7: Run Frontend (Optional)

```bash
cd frontend
npm install
npm run dev
```

---

## Configuration

### requirements.txt

```txt
# Agent Framework
agno>=1.0.0

# LLM
google-generativeai>=0.5.0

# Memory
mem0ai>=0.1.0

# Vector Database
chromadb>=0.4.0

# Backend
fastapi>=0.110.0
uvicorn>=0.27.0
pydantic>=2.0.0

# Utilities
python-dotenv>=1.0.0
httpx>=0.27.0
```

### .env.example

```env
# Required: Gemini API Key (free from Google AI Studio)
GOOGLE_API_KEY=your_gemini_api_key

# Optional: Mem0 Cloud (leave empty for local)
MEM0_API_KEY=

# App Config
ENVIRONMENT=development
LOG_LEVEL=INFO
MAX_ITERATIONS=5
```

---

## Usage Examples

### Example 1: Research Task

**Request:**
```bash
curl -X POST http://localhost:8000/api/execute \
  -H "Content-Type: application/json" \
  -d '{
    "goal": "Research the latest AI trends in food delivery industry",
    "user_id": "user_123"
  }'
```

**Response:**
```json
{
  "status": "success",
  "result": {
    "summary": "Key AI trends in food delivery include...",
    "findings": [
      {
        "trend": "Predictive demand forecasting",
        "relevance": "High - can optimize inventory",
        "source": "TechCrunch article, Jan 2024"
      }
    ],
    "recommendations": [
      "Implement demand prediction for weekends",
      "Consider AI chatbot for order taking"
    ]
  },
  "iterations": 2,
  "tools_used": ["duckduckgo_search", "knowledge_base_query"]
}
```

### Example 2: Business Analysis

**Request:**
```bash
curl -X POST http://localhost:8000/api/execute \
  -H "Content-Type: application/json" \
  -d '{
    "goal": "Compare my outlet pricing with competitors and suggest adjustments",
    "user_id": "user_123"
  }'
```

**Flow:**
```
1. [Planner] Creates 5-step analysis plan
2. [Executor] Searches competitor pricing online
3. [Executor] Retrieves user's pricing from ChromaDB
4. [Executor] Calculates margin differences
5. [Critic] Validates completeness → PASS
6. [Response] Returns comparison matrix + recommendations
```

### Example 3: Python SDK Usage

```python
from app.agents.team import ResearchTeam
from app.memory.mem0_client import MemoryClient

# Initialize
team = ResearchTeam()
memory = MemoryClient(user_id="user_123")

# Add context
memory.add("User runs 3 shawarma outlets near college campus")

# Execute goal
result = team.execute(
    goal="What pricing strategy should I use for the new chicken wrap?",
    context=memory.get_relevant_context()
)

print(result.summary)
print(result.recommendations)
```

---

## API Reference

### POST /api/execute

Execute an autonomous task.

**Request Body:**
```json
{
  "goal": "string (required)",
  "user_id": "string (required)",
  "max_iterations": "integer (optional, default: 5)",
  "tools_allowed": "array (optional)"
}
```

**Response:**
```json
{
  "status": "success | failed",
  "result": {
    "summary": "string",
    "findings": "array",
    "recommendations": "array"
  },
  "metadata": {
    "iterations": "integer",
    "tools_used": "array",
    "execution_time": "float"
  }
}
```

### GET /api/memory/{user_id}

Retrieve user memories.

### POST /api/knowledge/add

Add documents to knowledge base.

### GET /api/health

Health check endpoint.

---

## Roadmap

### Phase 1: Core (Week 1) ✅
- [x] Project setup
- [x] Basic Agno team orchestration
- [x] Planner → Executor → Critic flow
- [x] DuckDuckGo search integration

### Phase 2: Memory + RAG (Week 2)
- [ ] Mem0 integration
- [ ] ChromaDB setup
- [ ] Knowledge base population
- [ ] Context injection in prompts

### Phase 3: Guardrails (Week 3)
- [ ] Input validation
- [ ] Loop limits
- [ ] Tool whitelisting
- [ ] Output sanitization

### Phase 4: API + UI (Week 4)
- [ ] FastAPI endpoints
- [ ] Next.js dashboard
- [ ] Real-time execution status
- [ ] History view

### Future Enhancements
- [ ] Voice input support
- [ ] Webhook integrations
- [ ] Multi-tenant support
- [ ] Custom agent builder UI

---

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

## Acknowledgments

- [Agno](https://github.com/agno-agi/agno) - Agent framework
- [Mem0](https://mem0.ai/) - Memory layer
- [ChromaDB](https://www.trychroma.com/) - Vector database
- [Google Gemini](https://ai.google.dev/) - Language model

---

<p align="center">
  Built with ❤️ by Ansh Agrawal
</p>