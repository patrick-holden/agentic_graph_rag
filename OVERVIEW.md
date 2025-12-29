# GraphOS: Agentic Graph RAG Learning Overview

## Project Vision

This learning journey will guide you through building **GraphOS** - a production-grade Agentic Graph RAG system that transforms unstructured documents into queryable knowledge graphs using LLM-powered agents orchestrated by LangGraph.

By the end of this roadmap, you will have built a complete system that:
- Ingests PDFs and extracts structured knowledge
- Uses multiple specialized LLM agents to analyze, extract, merge, and optimize graph data
- Persists entities and relationships to Neo4j
- Provides natural language querying via Cypher translation
- Includes human-in-the-loop approval workflows
- Features production guardrails, observability, and containerized deployment

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              GraphOS Architecture                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   📄 Documents ──▶ 🔪 Chunker ──▶ 🤖 Agent Pipeline ──▶ 🗄️ Neo4j Graph      │
│                                          │                                   │
│                                    ┌─────┴─────┐                            │
│                                    │ LangGraph │                            │
│                                    │ Workflow  │                            │
│                                    └─────┬─────┘                            │
│                          ┌───────────────┼───────────────┐                  │
│                          ▼               ▼               ▼                  │
│                    ┌──────────┐   ┌──────────┐   ┌──────────┐              │
│                    │ Schema   │   │ Entity   │   │ Relation │              │
│                    │ Analyzer │──▶│ Extractor│──▶│ Optimizer│              │
│                    └──────────┘   └────┬─────┘   └──────────┘              │
│                                        │                                    │
│                                        ▼                                    │
│                                  ┌──────────┐                               │
│                                  │  Merger  │                               │
│                                  └──────────┘                               │
│                                                                              │
│   💬 Chat Interface ◀──── GraphCypherQAChain ◀──── Neo4j Knowledge Graph   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Learning Phases

The 16 detailed epics in [LEARNING_ROADMAP.md](LEARNING_ROADMAP.md) are organized into **5 strategic phases**:

| Phase | Name | Epics | Focus | Hours |
|-------|------|-------|-------|-------|
| **1** | Foundation | 1-3 | Environment, data loading, state models | 40-50 |
| **2** | Intelligence Layer | 4-8 | LLM integration and 4 specialized agents | 80-100 |
| **3** | Core Pipeline | 9-10 | Neo4j persistence and LangGraph orchestration | 50-65 |
| **4** | Production Features | 11-14 | Security, chat, UI, observability | 60-75 |
| **5** | Deployment & Analytics | 15-16 | Docker, CI/CD, graph algorithms | 50-60 |

**Total Estimated Effort: 280-350 hours over 4-6 months**

---

## Phase 1: Foundation (Epics 1-3)

### What You'll Build
- Development environment with Python, Neo4j, and all dependencies
- PDF/text document loading pipeline with token-aware chunking
- Pydantic data models for type-safe LLM structured output
- TypedDict state container for the LangGraph workflow

### Key Technologies
- **uv** - Fast Python package manager
- **Neo4j Desktop** - Graph database with APOC/GDS plugins
- **Chonkie** - Token-aware document chunking
- **Pydantic** - Data validation and structured output parsing

### Learning Outcomes
After Phase 1, you will understand:
- How to set up a reproducible Python environment
- Document preprocessing strategies for LLM consumption
- Why token-aware chunking matters for context windows
- Type-safe data modeling patterns for LLM applications

### Verification Milestone
```bash
# You should be able to:
pytest tests/test_loaders.py -v      # Load and chunk documents
pytest tests/test_state.py -v        # Validate Pydantic models
python -c "from src.pipeline.state import GraphState; print('✓')"
```

---

## Phase 2: Intelligence Layer (Epics 4-8)

### What You'll Build
- LLM client abstraction with retry logic and rate limiting
- **Schema Analysis Agent** - Discovers entity types from text
- **Entity Extraction Agent** - Extracts entities with structured output
- **Entity Merging Agent** - Deduplicates and consolidates entities
- **Relationship Optimization Agent** - Infers and validates relationships

### Key Technologies
- **LangChain** - LLM orchestration and structured output
- **OpenAI/Anthropic APIs** - Foundation model access
- **Pydantic with_structured_output()** - Type-safe LLM responses
- **Prompt Engineering** - Few-shot examples and chain-of-thought

### Learning Outcomes
After Phase 2, you will understand:
- How to build robust LLM clients with error handling
- Multi-agent architectures where agents have specialized roles
- Structured output parsing to constrain LLM responses
- Entity resolution and graph optimization techniques

### Verification Milestone
```bash
# You should be able to:
pytest tests/test_agents.py -v       # All 4 agents working
python -c "
from src.pipeline.agents import analyze_schema
result = analyze_schema({'chunks': ['John works at Acme Corp']})
print(f'Found {len(result[\"entity_types\"])} entity types')
"
```

---

## Phase 3: Core Pipeline (Epics 9-10)

### What You'll Build
- Neo4j persistence layer with MERGE operations
- Property flattening for nested Pydantic models
- **LangGraph StateGraph** orchestrating the full workflow
- Conditional routing based on extraction results
- Checkpointing for workflow resumption

### Key Technologies
- **Neo4j Python Driver** - Database connectivity
- **Cypher Query Language** - Graph data manipulation
- **LangGraph** - Stateful workflow orchestration
- **MemorySaver** - Workflow checkpointing

### Learning Outcomes
After Phase 3, you will understand:
- Graph database modeling and Cypher patterns
- How to persist complex Python objects to Neo4j
- LangGraph's StateGraph for multi-step workflows
- Conditional routing and workflow composition

### Verification Milestone
```bash
# You should be able to:
pytest tests/test_persist.py -v      # Neo4j writes working
pytest tests/test_orchestrator.py -v # Full pipeline runs
python src/pipeline/graph_orchestrator.py --input sample.pdf
# Check Neo4j Browser: MATCH (n) RETURN n LIMIT 25
```

---

## Phase 4: Production Features (Epics 11-14)

### What You'll Build
- **Guardrails** - PII redaction, schema allowlists, Cypher injection prevention
- **Chat Interface** - Natural language to Cypher translation
- **Human-in-the-Loop UI** - Streamlit approval workflow
- **Observability** - LangSmith tracing and evaluation framework

### Key Technologies
- **Regex patterns** - PII detection and redaction
- **GraphCypherQAChain** - NL to Cypher translation
- **Streamlit** - Interactive web UI
- **LangSmith** - LLM tracing and evaluation

### Learning Outcomes
After Phase 4, you will understand:
- Security patterns for LLM applications
- How to build conversational interfaces over knowledge graphs
- Human-in-the-loop patterns for AI systems
- LLM observability and evaluation strategies

### Verification Milestone
```bash
# You should be able to:
pytest tests/test_guardrails.py -v   # Security tests pass
python src/cli/chat_cypher.py        # Chat interface works
streamlit run src/cli/hil_app.py     # UI loads and functions
# LangSmith dashboard shows traces
```

---

## Phase 5: Deployment & Analytics (Epics 15-16)

### What You'll Build
- **Docker Compose** stack with app + Neo4j services
- CI/CD pipeline for automated testing
- **Graph algorithms** - PageRank, community detection, centrality
- Advanced analytics dashboard

### Key Technologies
- **Docker/Docker Compose** - Containerization
- **GitHub Actions** - CI/CD automation
- **Neo4j GDS** - Graph Data Science library
- **Cypher projections** - In-memory graph analytics

### Learning Outcomes
After Phase 5, you will understand:
- Containerizing Python applications with dependencies
- Multi-service orchestration with Docker Compose
- Graph algorithms and their applications
- Production deployment patterns

### Verification Milestone
```bash
# You should be able to:
docker-compose up -d                 # Full stack runs
docker-compose exec app pytest       # Tests pass in container
# Neo4j shows PageRank scores and community assignments
```

---

## Learning Workflow

### For Each Epic

```
┌─────────────────────────────────────────────────────────────────┐
│                     Epic Learning Cycle                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. READ        Review the epic's stories in LEARNING_ROADMAP  │
│        │                                                         │
│        ▼                                                         │
│   2. STUDY       Read linked resources, understand concepts     │
│        │                                                         │
│        ▼                                                         │
│   3. IMPLEMENT   Write code for each story, task by task        │
│        │                                                         │
│        ▼                                                         │
│   4. TEST        Run verification tests (pytest commands)       │
│        │                                                         │
│        ▼                                                         │
│   5. VERIFY      Complete milestone checklist                   │
│        │                                                         │
│        ▼                                                         │
│   6. REFLECT     What worked? What was challenging?             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Recommended Pace

| Schedule | Weekly Hours | Duration | Best For |
|----------|--------------|----------|----------|
| Intensive | 15-20 hrs | 4 months | Full-time learners |
| Moderate | 8-12 hrs | 5 months | Part-time with focus |
| Relaxed | 4-6 hrs | 6+ months | Busy professionals |

### Tips for Success

1. **Don't skip foundations** - Phases 1-2 set up everything that follows
2. **Test as you go** - Each story has verification tests for a reason
3. **Use the reference implementation** - Compare your code to the existing codebase
4. **Take notes** - Document your learnings and gotchas
5. **Build incrementally** - Each epic builds on the previous ones

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Runtime** | Python 3.11+ | Core language |
| **Package Management** | uv | Fast dependency resolution |
| **LLM Framework** | LangChain | Agent orchestration |
| **Workflow Engine** | LangGraph | Stateful multi-step pipelines |
| **Graph Database** | Neo4j | Knowledge graph storage |
| **Data Validation** | Pydantic | Structured LLM output |
| **Document Processing** | Chonkie | Token-aware chunking |
| **Observability** | LangSmith | Tracing and evaluation |
| **UI Framework** | Streamlit | Human-in-the-loop interface |
| **Containerization** | Docker | Deployment packaging |

---

## Quick Reference

| Resource | Location |
|----------|----------|
| Detailed Roadmap | [LEARNING_ROADMAP.md](LEARNING_ROADMAP.md) |
| Source Code | [src/](src/) |
| Configuration | [src/config/settings.py](src/config/settings.py) |
| Agent Implementations | [src/pipeline/agents.py](src/pipeline/agents.py) |
| LangGraph Workflow | [src/pipeline/graph_orchestrator.py](src/pipeline/graph_orchestrator.py) |
| Neo4j Persistence | [src/pipeline/persist.py](src/pipeline/persist.py) |
| Chat Interface | [src/cli/chat_cypher.py](src/cli/chat_cypher.py) |
| Streamlit UI | [src/cli/hil_app.py](src/cli/hil_app.py) |

---

## Getting Started

1. **Read this overview** to understand the big picture
2. **Open [LEARNING_ROADMAP.md](LEARNING_ROADMAP.md)** for detailed stories
3. **Start with Epic 1, Story 1.1** - Install Python and uv
4. **Follow the verification tests** to confirm your progress
5. **Complete each milestone** before moving to the next epic

Good luck on your learning journey! 🚀
