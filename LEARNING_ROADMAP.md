# Agentic Graph RAG - Complete Learning Roadmap

## Overview

This roadmap breaks down the entire Agentic Graph RAG system into **16 Epics** spanning approximately **4-6 months** of part-time learning. Each Epic represents a coherent milestone with working, testable code.

### T-Shirt Sizing Key
| Size | Hours | Description |
|------|-------|-------------|
| XS | 1-2 | Simple config or single function |
| S | 2-4 | Single module with tests |
| M | 4-8 | Multiple related components |
| L | 8-16 | Complex integration work |
| XL | 16-24 | Major subsystem |

### Total Estimated Hours: ~280-350 hours

---

## Roadmap Summary

| Epic | Name | Size | Hours | Milestone |
|------|------|------|-------|-----------|
| 1 | Foundation & Environment | M | 6-8 | Dev environment working |
| 2 | Document Loading & Chunking | M | 8-10 | Can load and chunk any document |
| 3 | State Management & Data Models | M | 6-8 | Pydantic models validated |
| 4 | LLM Integration Layer | L | 12-16 | Can call LLMs with structured output |
| 5 | Schema Analysis Agent | M | 8-10 | Auto-generates schemas from docs |
| 6 | Entity Extraction Agent | L | 12-16 | Extracts entities from chunks |
| 7 | Entity Merging Agent | M | 8-10 | Deduplicates entities |
| 8 | Relationship Optimization Agent | M | 8-10 | Validates relationships |
| 9 | Neo4j Persistence Layer | L | 12-16 | Writes graphs to Neo4j |
| 10 | LangGraph Orchestration | XL | 20-24 | Full pipeline working |
| 11 | Guardrails & Security | M | 8-10 | PII redaction, schema filtering |
| 12 | Query & Chat Interface | L | 12-16 | Natural language to Cypher |
| 13 | Human-in-the-Loop UI | M | 8-10 | Streamlit approval flow |
| 14 | Observability & Evaluation | M | 8-10 | LangSmith integration |
| 15 | Containerization & Deployment | L | 12-16 | Docker Compose stack |
| 16 | Advanced Analytics | L | 12-16 | Graph algorithms in notebooks |

---

## EPIC 1: Foundation & Environment Setup
**Size: M (6-8 hours) | Milestone: Development environment fully operational**

### Learning Objectives
- Understand Python project structure for production applications
- Learn environment variable management patterns
- Set up local Neo4j and understand graph database basics
- Configure IDE and tooling for the project

### Story 1.1: Project Scaffolding
**Size: S (2 hours)**

**Description:** Create the basic project structure with proper Python packaging.

**Tasks:**
1. Create directory structure:
   ```
   my_graph_rag/
   ├── src/
   │   ├── __init__.py
   │   ├── config/
   │   ├── database/
   │   ├── loaders/
   │   ├── pipeline/
   │   ├── cli/
   │   └── evals/
   ├── tests/
   ├── data/
   ├── notebooks/
   ├── devops/
   └── docs/
   ```
2. Initialize git repository
3. Create `.gitignore` for Python projects
4. Create `requirements.txt` with initial dependencies

**Acceptance Criteria:**
- [ ] `python -c "import src"` works without error
- [ ] Git repository initialized with `.gitignore`
- [ ] All directories created with `__init__.py` where needed

**Verification Test:**
```python
# tests/test_project_structure.py
import os
def test_project_structure():
    required_dirs = ['src', 'src/config', 'src/database', 'src/loaders',
                     'src/pipeline', 'src/cli', 'tests', 'data']
    for d in required_dirs:
        assert os.path.isdir(d), f"Missing directory: {d}"
```

---

### Story 1.2: Environment Configuration System
**Size: S (2 hours)**

**Description:** Build a centralized configuration system using environment variables.

**Tasks:**
1. Create `.env.example` template file
2. Implement `src/config/settings.py` with:
   - python-dotenv loading
   - NEO4J_CONFIG dictionary
   - BUDGET_CONFIG dictionary
   - LLM provider configs
3. Add validation for required variables

**Acceptance Criteria:**
- [ ] `.env.example` documents all required variables
- [ ] `settings.py` loads from `.env` file
- [ ] Missing required variables raise clear errors
- [ ] Config dictionaries accessible via import

**Verification Test:**
```python
# tests/test_config.py
import os
import pytest

def test_config_loads_from_env(monkeypatch):
    monkeypatch.setenv("NEO4J_URI", "bolt://localhost:7687")
    monkeypatch.setenv("NEO4J_USER", "neo4j")
    monkeypatch.setenv("NEO4J_PASSWORD", "test")

    # Force reload
    import importlib
    from src.config import settings
    importlib.reload(settings)

    assert settings.NEO4J_CONFIG["uri"] == "bolt://localhost:7687"

def test_missing_config_raises():
    # Test that missing required config raises appropriate error
    pass  # Implement based on your validation approach
```

---

### Story 1.3: Neo4j Local Setup
**Size: S (2 hours)**

**Description:** Install and configure Neo4j locally using Docker.

**Tasks:**
1. Create `docker-compose.neo4j.yml` for Neo4j only
2. Configure with APOC and GDS plugins
3. Create bootstrap Cypher script for constraints
4. Document connection testing

**Acceptance Criteria:**
- [ ] `docker-compose up neo4j` starts Neo4j
- [ ] Neo4j Browser accessible at http://localhost:7474
- [ ] Can connect via Bolt at bolt://localhost:7687
- [ ] APOC functions available (test with `RETURN apoc.version()`)

**Verification Test:**
```python
# tests/test_neo4j_connection.py
import pytest
from neo4j import GraphDatabase

@pytest.fixture
def neo4j_driver():
    driver = GraphDatabase.driver(
        "bolt://localhost:7687",
        auth=("neo4j", "your-password")
    )
    yield driver
    driver.close()

def test_neo4j_connection(neo4j_driver):
    with neo4j_driver.session() as session:
        result = session.run("RETURN 1 AS n")
        assert result.single()["n"] == 1

def test_apoc_available(neo4j_driver):
    with neo4j_driver.session() as session:
        result = session.run("RETURN apoc.version() AS version")
        assert result.single()["version"] is not None
```

---

### Story 1.4: Development Tooling
**Size: XS (1 hour)**

**Description:** Set up pytest, linting, and IDE configuration.

**Tasks:**
1. Configure pytest in `pyproject.toml` or `pytest.ini`
2. Add `conftest.py` with shared fixtures
3. Create VS Code settings for the project
4. Set up pre-commit hooks (optional)

**Acceptance Criteria:**
- [ ] `pytest` runs and discovers tests
- [ ] Test fixtures available project-wide
- [ ] IDE recognizes project structure

**Verification Test:**
```bash
pytest --collect-only  # Should find all test files
```

---

### Epic 1 Milestone Checklist
- [ ] All 4 stories completed
- [ ] `pytest tests/` passes all tests
- [ ] Neo4j running and accessible
- [ ] Configuration system working
- [ ] Ready to build application logic

---

## EPIC 2: Document Loading & Chunking
**Size: M (8-10 hours) | Milestone: Can load PDF/text and produce semantic chunks**

### Learning Objectives
- Understand document parsing strategies and fallback patterns
- Learn token-aware chunking vs character-based chunking
- Implement robust error handling with graceful degradation
- Track source attribution (spans) for extracted content

### Story 2.1: Basic Text File Loading
**Size: XS (1-2 hours)**

**Description:** Create a simple text file loader as the foundation.

**Tasks:**
1. Create `src/loaders/__init__.py`
2. Create `src/loaders/pdf_loader.py` with `load_text_file(path: str) -> Dict`
3. Return structure: `{"id": path, "text": content}`
4. Handle encoding issues (UTF-8 with fallback)

**Acceptance Criteria:**
- [ ] Can load `.txt` files
- [ ] Returns consistent dictionary structure
- [ ] Handles missing files with clear error
- [ ] Handles encoding issues gracefully

**Verification Test:**
```python
# tests/test_loaders.py
import tempfile
import os
from src.loaders.pdf_loader import load_text_file

def test_load_text_file():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write("Hello, world!")
        f.flush()
        result = load_text_file(f.name)
        assert result["id"] == f.name
        assert result["text"] == "Hello, world!"
    os.unlink(f.name)

def test_load_missing_file_raises():
    import pytest
    with pytest.raises(FileNotFoundError):
        load_text_file("/nonexistent/file.txt")
```

---

### Story 2.2: PDF Loading with Fallbacks
**Size: S (2-3 hours)**

**Description:** Implement PDF loading with multiple fallback strategies.

**Tasks:**
1. Add PyPDFLoader as primary PDF parser
2. Add pypdf as first fallback
3. Add raw text read as final fallback
4. Implement `load_pdf(path: str) -> Dict` function
5. Auto-detect file type from extension

**Acceptance Criteria:**
- [ ] PDFs load successfully with PyPDFLoader
- [ ] Falls back to pypdf if PyPDFLoader fails
- [ ] Falls back to text read as last resort
- [ ] File type auto-detected from extension
- [ ] Consistent return format regardless of method used

**Verification Test:**
```python
# tests/test_pdf_loader.py
from src.loaders.pdf_loader import load_pdf
import os

def test_load_pdf_returns_dict():
    # Use a sample PDF in data/ directory
    result = load_pdf("data/sample.pdf")
    assert "id" in result
    assert "text" in result
    assert len(result["text"]) > 0

def test_load_pdf_fallback_to_text():
    # Test with a .txt file to verify routing
    result = load_pdf("data/sample_content.txt")
    assert "text" in result
```

---

### Story 2.3: Character-Based Chunking (Baseline)
**Size: S (2 hours)**

**Description:** Implement RecursiveCharacterTextSplitter as baseline chunking.

**Tasks:**
1. Implement `chunk_docs_simple(docs, chunk_size, overlap) -> List[Dict]`
2. Use LangChain's RecursiveCharacterTextSplitter
3. Return chunk structure with metadata:
   ```python
   {
       "doc_id": str,
       "chunk_index": int,
       "text": str,
       "span": (start, end),
       "chunker_type": "langchain"
   }
   ```

**Acceptance Criteria:**
- [ ] Chunks text into specified sizes
- [ ] Maintains overlap between chunks
- [ ] Tracks span (start/end positions) for attribution
- [ ] Returns list of chunk dictionaries

**Verification Test:**
```python
# tests/test_chunking.py
from src.loaders.pdf_loader import chunk_docs_simple

def test_chunk_docs_simple():
    docs = [{"id": "test.txt", "text": "A" * 1000}]
    chunks = chunk_docs_simple(docs, chunk_size=200, chunk_overlap=50)

    assert len(chunks) > 1
    assert all("doc_id" in c for c in chunks)
    assert all("chunk_index" in c for c in chunks)
    assert all("span" in c for c in chunks)
    assert chunks[0]["chunker_type"] == "langchain"

def test_chunk_overlap():
    docs = [{"id": "test.txt", "text": "ABCDEFGHIJ" * 100}]
    chunks = chunk_docs_simple(docs, chunk_size=100, chunk_overlap=20)

    # Verify overlap exists
    if len(chunks) > 1:
        end_of_first = chunks[0]["text"][-20:]
        start_of_second = chunks[1]["text"][:20]
        # There should be some overlap
        assert len(set(end_of_first) & set(start_of_second)) > 0
```

---

### Story 2.4: Token-Aware Chunking with Chonkie
**Size: M (3-4 hours)**

**Description:** Implement semantic, token-aware chunking using Chonkie library.

**Tasks:**
1. Install and configure Chonkie TokenChunker
2. Implement `chunk_docs(docs, chunk_size, overlap) -> List[Dict]`
3. Add fallback to character-based chunking if Chonkie fails
4. Preserve span information from Chonkie Chunk objects
5. Add chunker_type metadata to distinguish methods

**Acceptance Criteria:**
- [ ] Chonkie TokenChunker used as primary method
- [ ] Falls back to RecursiveCharacterTextSplitter on failure
- [ ] Token counts respected (not character counts)
- [ ] Span information preserved
- [ ] chunker_type indicates which method was used

**Verification Test:**
```python
# tests/test_token_chunking.py
from src.loaders.pdf_loader import chunk_docs

def test_chunk_docs_uses_chonkie():
    docs = [{"id": "test.txt", "text": "This is a test document. " * 500}]
    chunks = chunk_docs(docs, chunk_size=100, chunk_overlap=20)

    assert len(chunks) > 0
    # If Chonkie is available, it should be used
    # chunker_type will be "chonkie" or "langchain" (fallback)
    assert chunks[0]["chunker_type"] in ["chonkie", "langchain"]

def test_chunk_docs_fallback():
    # This tests that fallback works even if we force it
    # Implementation detail: could mock Chonkie to fail
    pass

def test_chunk_preserves_spans():
    docs = [{"id": "test.txt", "text": "Hello world. This is a test."}]
    chunks = chunk_docs(docs, chunk_size=1000, chunk_overlap=0)

    for chunk in chunks:
        assert "span" in chunk
        start, end = chunk["span"]
        assert isinstance(start, int)
        assert isinstance(end, int)
        assert start >= 0
        assert end > start
```

---

### Story 2.5: Unified Loading Interface
**Size: S (2 hours)**

**Description:** Create a clean public API that combines loading and chunking.

**Tasks:**
1. Refactor to expose clean public functions
2. Add logging throughout the loading process
3. Handle edge cases (empty files, very large files)
4. Add type hints throughout

**Acceptance Criteria:**
- [ ] Single entry point: `load_and_chunk(path, chunk_size, overlap)`
- [ ] Comprehensive logging at each step
- [ ] Type hints on all public functions
- [ ] Edge cases handled gracefully

**Verification Test:**
```python
# tests/test_loader_integration.py
from src.loaders.pdf_loader import load_pdf, chunk_docs
import logging

def test_full_loading_pipeline():
    doc = load_pdf("data/sample_content.txt")
    chunks = chunk_docs([doc], chunk_size=500, chunk_overlap=50)

    assert len(chunks) > 0
    for chunk in chunks:
        assert chunk["doc_id"] == doc["id"]
        assert len(chunk["text"]) > 0

def test_empty_file_handling():
    import tempfile
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write("")
        f.flush()
        doc = load_pdf(f.name)
        chunks = chunk_docs([doc])
        # Should handle gracefully - either empty list or single empty chunk
        assert isinstance(chunks, list)
```

---

### Epic 2 Milestone Checklist
- [ ] All 5 stories completed
- [ ] Can load PDF files with fallback chain
- [ ] Can load text files
- [ ] Token-aware chunking working with Chonkie
- [ ] Fallback to character chunking works
- [ ] All chunks have proper metadata (doc_id, span, chunker_type)
- [ ] `pytest tests/test_loaders.py tests/test_chunking.py` passes

---

## EPIC 3: State Management & Data Models
**Size: M (6-8 hours) | Milestone: All Pydantic models defined and validated**

### Learning Objectives
- Master Pydantic for data validation and serialization
- Understand TypedDict for workflow state management
- Design schemas that support LLM structured output
- Learn to create self-documenting data models

### Story 3.1: Schema Definition Models
**Size: S (2 hours)**

**Description:** Create Pydantic models for entity and relationship type definitions.

**Tasks:**
1. Create `src/pipeline/state.py`
2. Define `EntityType` model with name, description, required_properties
3. Define `RelationshipType` model with name, description, from_entity, to_entity

**Acceptance Criteria:**
- [ ] EntityType validates name and description are non-empty
- [ ] RelationshipType validates from/to entities exist
- [ ] Models serialize to JSON correctly
- [ ] Models work with LLM structured output

**Verification Test:**
```python
# tests/test_state_models.py
from src.pipeline.state import EntityType, RelationshipType

def test_entity_type_creation():
    et = EntityType(name="Person", description="A human being",
                    required_properties=["name", "age"])
    assert et.name == "Person"
    assert len(et.required_properties) == 2

def test_relationship_type_creation():
    rt = RelationshipType(name="WORKS_FOR", description="Employment",
                          from_entity="Person", to_entity="Company")
    assert rt.from_entity == "Person"

def test_json_serialization():
    et = EntityType(name="Person", description="A human")
    json_str = et.model_dump_json()
    assert "Person" in json_str
```

---

### Story 3.2: Entity and Relationship Data Models
**Size: S (2 hours)**

**Description:** Create models for extracted entities and relationships.

**Tasks:**
1. Define `Entity` model: id, type, name, properties, source_doc, source_span, rationale
2. Define `Relationship` model: type, source_id, target_id, properties, confidence, rationale
3. Add validation for required fields

**Acceptance Criteria:**
- [ ] Entity has unique ID field
- [ ] Relationship links entities by ID
- [ ] Source attribution (doc, span) tracked
- [ ] Confidence scores between 0-1

**Verification Test:**
```python
# tests/test_entity_models.py
from src.pipeline.state import Entity, Relationship

def test_entity_creation():
    entity = Entity(
        id="person_001", type="Person", name="John Doe",
        properties={"age": 30}, source_doc="doc1.pdf",
        source_span=(100, 200), rationale="Found in intro"
    )
    assert entity.id == "person_001"

def test_relationship_creation():
    rel = Relationship(
        type="WORKS_FOR", source_id="person_001", target_id="company_001",
        properties={"since": "2020"}, confidence=0.95,
        rationale="Explicit statement"
    )
    assert rel.confidence == 0.95
```

---

### Story 3.3: Agent Output Models
**Size: M (2-3 hours)**

**Description:** Create models for each agent's structured output.

**Tasks:**
1. `AnalysisOutput`: entity_types, relationship_types, rationale
2. `ExtractionOutput`: entities, relationships, chunk_index, rationale
3. `MergeOutput`: canonical_entities, entity_id_map, rationale
4. `OptimizeOutput`: kept_relationships, removed_relationships, rationale

**Acceptance Criteria:**
- [ ] Each output model matches agent requirements
- [ ] All models include rationale for explainability
- [ ] Models support nested Entity/Relationship objects
- [ ] entity_id_map typed as Dict[str, str]

**Verification Test:**
```python
# tests/test_output_models.py
from src.pipeline.state import (AnalysisOutput, ExtractionOutput,
                                 MergeOutput, OptimizeOutput,
                                 EntityType, Entity, Relationship)

def test_analysis_output():
    output = AnalysisOutput(
        entity_types=[EntityType(name="Person", description="Human")],
        relationship_types=[], rationale="Simple schema"
    )
    assert len(output.entity_types) == 1

def test_merge_output_id_map():
    output = MergeOutput(
        canonical_entities=[], entity_id_map={"old": "new"},
        rationale="Merged"
    )
    assert output.entity_id_map["old"] == "new"
```

---

### Story 3.4: Workflow State TypedDict
**Size: S (2 hours)**

**Description:** Create the main GraphState TypedDict for LangGraph workflow.

**Tasks:**
1. Define `GraphState` TypedDict with all workflow fields
2. Create `init_state()` helper function
3. Document each field's purpose

**Acceptance Criteria:**
- [ ] TypedDict provides IDE type hints
- [ ] All workflow stages represented
- [ ] Optional fields for unexecuted stages
- [ ] Error accumulation list included

**Verification Test:**
```python
# tests/test_graph_state.py
from src.pipeline.state import GraphState, init_state

def test_init_state():
    state = init_state(
        research_focus="Test", docs=[{"id": "test.txt", "text": "Hello"}]
    )
    assert state["research_focus"] == "Test"
    assert state["errors"] == []
    assert state["analyzed_schema"] is None
```

---

### Epic 3 Milestone Checklist
- [ ] All 4 stories completed
- [ ] All Pydantic models validate correctly
- [ ] JSON serialization/deserialization works
- [ ] GraphState TypedDict ready for LangGraph
- [ ] `pytest tests/test_state*.py` passes

---

## EPIC 4: LLM Integration Layer
**Size: L (12-16 hours) | Milestone: Can invoke LLMs with structured output**

### Learning Objectives
- Integrate multiple LLM providers (Ollama, Cerebras)
- Implement structured output parsing with fallbacks
- Build retry logic with exponential backoff
- Track token usage for budget management

### Story 4.1: Ollama Integration
**Size: S (2-3 hours)**

**Description:** Set up ChatOllama as the primary local LLM.

**Tasks:**
1. Install langchain-ollama
2. Create LLM factory function in `src/pipeline/agents.py`
3. Configure model, temperature, and JSON format
4. Test basic invocation

**Acceptance Criteria:**
- [ ] Can invoke Ollama models
- [ ] Temperature configurable
- [ ] JSON output format supported
- [ ] Connection errors handled gracefully

**Verification Test:**
```python
# tests/test_llm_integration.py
import pytest
from src.pipeline.agents import get_llm

@pytest.mark.integration
def test_ollama_invocation():
    llm = get_llm(provider="ollama", model="mistral")
    response = llm.invoke("Say hello in JSON format")
    assert response.content is not None
```

---

### Story 4.2: Cerebras/Cloud Fallback
**Size: S (2-3 hours)**

**Description:** Add Cerebras as cloud LLM fallback.

**Tasks:**
1. Install langchain-cerebras
2. Add API key configuration
3. Implement provider switching logic
4. Test cloud invocation

**Acceptance Criteria:**
- [ ] Cerebras API key loaded from config
- [ ] Can switch between Ollama and Cerebras
- [ ] API errors handled with clear messages
- [ ] Rate limiting respected

**Verification Test:**
```python
# tests/test_cerebras.py
import pytest
from src.pipeline.agents import get_llm

@pytest.mark.integration
def test_cerebras_invocation():
    llm = get_llm(provider="cerebras")
    response = llm.invoke("Say hello")
    assert response.content is not None
```

---

### Story 4.3: Structured Output Parsing
**Size: M (4-5 hours)**

**Description:** Implement robust structured output with multiple fallbacks.

**Tasks:**
1. Implement `_invoke_structured(pydantic_cls, messages)` function
2. Primary: Use `llm.with_structured_output()`
3. Fallback 1: Parse JSON from response manually
4. Fallback 2: Clean markdown code blocks, then parse
5. Return validated Pydantic object

**Acceptance Criteria:**
- [ ] Structured output works with cooperative LLMs
- [ ] Falls back gracefully when structured output fails
- [ ] Handles markdown-wrapped JSON
- [ ] Returns validated Pydantic models

**Verification Test:**
```python
# tests/test_structured_output.py
from src.pipeline.agents import _invoke_structured
from src.pipeline.state import EntityType
from pydantic import BaseModel
from typing import List

class TestOutput(BaseModel):
    items: List[str]

def test_structured_output_parsing():
    # Mock or use real LLM
    messages = [("human", "List 3 colors as JSON")]
    result = _invoke_structured(TestOutput, messages)
    assert isinstance(result, TestOutput)
    assert len(result.items) > 0
```

---

### Story 4.4: Retry Logic with Tenacity
**Size: S (2-3 hours)**

**Description:** Add retry decorators for LLM reliability.

**Tasks:**
1. Install tenacity
2. Create retry decorator with exponential backoff
3. Apply to all LLM invocation functions
4. Configure max retries and wait times

**Acceptance Criteria:**
- [ ] Transient failures retried automatically
- [ ] Exponential backoff between retries
- [ ] Max retry limit enforced
- [ ] Final failure raises clear exception

**Verification Test:**
```python
# tests/test_retry.py
from unittest.mock import Mock, patch
from src.pipeline.agents import invoke_with_retry

def test_retry_on_failure():
    mock_llm = Mock()
    mock_llm.invoke.side_effect = [Exception("Timeout"), "Success"]

    result = invoke_with_retry(mock_llm, "test")
    assert result == "Success"
    assert mock_llm.invoke.call_count == 2
```

---

### Story 4.5: Token Usage Tracking
**Size: S (2-3 hours)**

**Description:** Extract and track token usage from LLM responses.

**Tasks:**
1. Implement `_account_usage(response)` function
2. Extract usage_metadata from LLM response
3. Integrate with Budget class (from Epic 11, stub for now)
4. Log token usage

**Acceptance Criteria:**
- [ ] Token counts extracted from responses
- [ ] Input and output tokens tracked separately
- [ ] Works with both Ollama and Cerebras
- [ ] Graceful handling when metadata unavailable

**Verification Test:**
```python
# tests/test_token_tracking.py
from src.pipeline.agents import _account_usage

def test_account_usage_extraction():
    # Mock response with usage metadata
    class MockResponse:
        usage_metadata = {"input_tokens": 100, "output_tokens": 50}

    usage = _account_usage(MockResponse())
    assert usage["input_tokens"] == 100
    assert usage["output_tokens"] == 50
```

---

### Epic 4 Milestone Checklist
- [ ] All 5 stories completed
- [ ] Ollama integration working
- [ ] Cerebras fallback configured
- [ ] Structured output with fallbacks working
- [ ] Retry logic tested
- [ ] Token tracking functional
- [ ] `pytest tests/test_llm*.py tests/test_structured*.py` passes

---

## EPIC 5: Schema Analysis Agent
**Size: M (8-10 hours) | Milestone: Auto-generates knowledge graph schemas from documents**

### Learning Objectives
- Design effective LLM prompts for schema analysis
- Understand domain-agnostic schema generation
- Implement the first complete agent in the pipeline
- Learn prompt engineering best practices

### Story 5.1: Analysis Prompt Design
**Size: M (3-4 hours)**

**Description:** Create the prompt template for schema analysis.

**Tasks:**
1. Create `_analyze_prompt` ChatPromptTemplate
2. System message: Role as schema expert
3. Human message: Research focus + document preview
4. Include examples of good entity/relationship types
5. Specify JSON output format

**Acceptance Criteria:**
- [ ] Prompt clearly defines the task
- [ ] Research focus incorporated
- [ ] Document preview limited to ~1000 chars
- [ ] Output format specified clearly

**Verification Test:**
```python
# tests/test_analyze_prompt.py
from src.pipeline.agents import _analyze_prompt

def test_prompt_formatting():
    messages = _analyze_prompt.format_messages(
        focus="Scientific research", preview="This paper discusses..."
    )
    assert len(messages) == 2  # System + Human
    assert "Scientific research" in messages[1].content
```

---

### Story 5.2: Schema Analysis Function
**Size: M (3-4 hours)**

**Description:** Implement the `analyze_schema()` function.

**Tasks:**
1. Create `analyze_schema(state: GraphState) -> GraphState`
2. Extract document preview from first doc
3. Invoke LLM with structured output → AnalysisOutput
4. Merge with user-provided entity/relationship types
5. Update state with analyzed_schema
6. Add comprehensive logging

**Acceptance Criteria:**
- [ ] Returns AnalysisOutput with entity and relationship types
- [ ] Merges user-provided types if present
- [ ] Handles empty documents gracefully
- [ ] Logs entity/relationship type counts

**Verification Test:**
```python
# tests/test_analyze_schema.py
from src.pipeline.agents import analyze_schema
from src.pipeline.state import init_state

@pytest.mark.integration
def test_analyze_schema():
    state = init_state(
        research_focus="Business relationships",
        docs=[{"id": "test", "text": "Acme Corp hired John as CEO..."}]
    )
    result = analyze_schema(state)

    assert result["analyzed_schema"] is not None
    assert len(result["analyzed_schema"].entity_types) > 0
```

---

### Story 5.3: Schema Validation
**Size: S (2 hours)**

**Description:** Validate and sanitize generated schemas.

**Tasks:**
1. Validate entity type names (alphanumeric)
2. Validate relationship type names
3. Check from/to entity references exist
4. Remove invalid types with warnings

**Acceptance Criteria:**
- [ ] Invalid characters sanitized
- [ ] Missing references logged as warnings
- [ ] Empty schemas raise clear error
- [ ] Valid schemas pass through unchanged

**Verification Test:**
```python
# tests/test_schema_validation.py
from src.pipeline.agents import validate_schema
from src.pipeline.state import AnalysisOutput, EntityType, RelationshipType

def test_sanitize_entity_names():
    output = AnalysisOutput(
        entity_types=[EntityType(name="Person Type!", description="Test")],
        relationship_types=[], rationale="Test"
    )
    validated = validate_schema(output)
    assert validated.entity_types[0].name == "Person_Type_"
```

---

### Epic 5 Milestone Checklist
- [ ] All 3 stories completed
- [ ] Can analyze any document and generate schema
- [ ] Schema validation working
- [ ] User-provided types merged correctly
- [ ] Integration test passes with real LLM
- [ ] `pytest tests/test_analyze*.py` passes

---

## EPIC 6: Entity Extraction Agent
**Size: L (12-16 hours) | Milestone: Extracts entities and relationships from document chunks**

### Learning Objectives
- Design extraction prompts that produce consistent output
- Implement parallel processing with ThreadPoolExecutor
- Generate stable, reproducible entity IDs
- Handle extraction errors gracefully per-chunk

### Story 6.1: Extraction Prompt Design
**Size: M (3-4 hours)**

**Description:** Create the prompt template for entity/relationship extraction.

**Tasks:**
1. Create `_extract_prompt` ChatPromptTemplate
2. System message: Detailed extraction instructions
3. Include schema (entity types, relationship types) in prompt
4. Human message: Chunk text to analyze
5. Specify ExtractionOutput JSON format

**Acceptance Criteria:**
- [ ] Prompt includes schema definitions
- [ ] Clear instructions for entity identification
- [ ] Relationship extraction guidance included
- [ ] Output format matches ExtractionOutput model

**Verification Test:**
```python
# tests/test_extract_prompt.py
from src.pipeline.agents import _extract_prompt

def test_extraction_prompt_includes_schema():
    messages = _extract_prompt.format_messages(
        schema="EntityTypes: Person, Company",
        chunk="John works at Acme Corp..."
    )
    assert "Person" in messages[0].content
    assert "John works at Acme" in messages[1].content
```

---

### Story 6.2: Stable ID Generation
**Size: S (2 hours)**

**Description:** Implement deterministic entity ID generation.

**Tasks:**
1. Create `stable_id(entity_type, name, properties) -> str` function
2. Use MD5 hash of normalized inputs
3. Return first 16 characters for readability
4. Ensure same entity always gets same ID

**Acceptance Criteria:**
- [ ] Same input always produces same ID
- [ ] IDs are URL-safe strings
- [ ] Collision probability acceptably low
- [ ] Works with missing properties

**Verification Test:**
```python
# tests/test_stable_id.py
from src.pipeline.agents import stable_id

def test_stable_id_deterministic():
    id1 = stable_id("Person", "John Doe", {"age": 30})
    id2 = stable_id("Person", "John Doe", {"age": 30})
    assert id1 == id2

def test_stable_id_different_for_different_entities():
    id1 = stable_id("Person", "John Doe", {})
    id2 = stable_id("Person", "Jane Doe", {})
    assert id1 != id2
```

---

### Story 6.3: Single Chunk Extraction
**Size: M (4-5 hours)**

**Description:** Implement extraction for a single chunk.

**Tasks:**
1. Create `run_extractor_on_chunk(chunk, schema) -> ExtractionOutput`
2. Format prompt with schema and chunk text
3. Invoke LLM with structured output
4. Generate stable IDs for extracted entities
5. Track source_doc and source_span
6. Apply PII redaction (stub, implemented in Epic 11)

**Acceptance Criteria:**
- [ ] Extracts entities matching schema types
- [ ] Extracts relationships between entities
- [ ] Entity IDs generated consistently
- [ ] Source attribution preserved
- [ ] Handles empty extractions gracefully

**Verification Test:**
```python
# tests/test_chunk_extraction.py
from src.pipeline.agents import run_extractor_on_chunk
from src.pipeline.state import AnalysisOutput, EntityType

@pytest.mark.integration
def test_extract_from_chunk():
    schema = AnalysisOutput(
        entity_types=[EntityType(name="Person", description="Human")],
        relationship_types=[], rationale="Test"
    )
    chunk = {"doc_id": "test.txt", "chunk_index": 0,
             "text": "John is a software engineer.", "span": (0, 30)}

    result = run_extractor_on_chunk(chunk, schema)

    assert result.chunk_index == 0
    assert len(result.entities) > 0
```

---

### Story 6.4: Parallel Chunk Processing
**Size: M (3-4 hours)**

**Description:** Process multiple chunks concurrently.

**Tasks:**
1. Create `extract_all_chunks(state) -> GraphState`
2. Use ThreadPoolExecutor with configurable workers
3. Process chunks in parallel
4. Collect results and sort by chunk_index
5. Accumulate errors without failing entire batch
6. Log progress and warnings

**Acceptance Criteria:**
- [ ] Parallel processing using thread pool
- [ ] Configurable concurrency (default: 6)
- [ ] Errors accumulated, not raised immediately
- [ ] Results sorted by chunk index
- [ ] Warning if < 3 entities extracted total

**Verification Test:**
```python
# tests/test_parallel_extraction.py
from src.pipeline.agents import extract_all_chunks
from src.pipeline.state import init_state

def test_parallel_extraction():
    state = init_state(
        research_focus="Test",
        docs=[{"id": "test", "text": "..."}],
        chunks=[
            {"doc_id": "test", "chunk_index": 0, "text": "John...", "span": (0,10)},
            {"doc_id": "test", "chunk_index": 1, "text": "Jane...", "span": (10,20)},
        ]
    )
    # Mock or use real extraction
    result = extract_all_chunks(state)

    assert "extractions" in result
    assert result["extractions"][0].chunk_index == 0  # Sorted
```

---

### Epic 6 Milestone Checklist
- [ ] All 4 stories completed
- [ ] Can extract entities from any chunk
- [ ] Parallel processing working
- [ ] Stable IDs generated correctly
- [ ] Source attribution preserved
- [ ] `pytest tests/test_extract*.py` passes

---

## EPIC 7: Entity Merging Agent
**Size: M (8-10 hours) | Milestone: Deduplicates and merges similar entities**

### Learning Objectives
- Understand entity resolution challenges
- Design prompts for similarity judgment
- Implement ID remapping for relationships
- Handle merge conflicts gracefully

### Story 7.1: Entity Grouping
**Size: S (2 hours)**

**Description:** Group extracted entities by type for merging.

**Tasks:**
1. Create function to collect entities from all ExtractionOutputs
2. Group entities by entity type
3. Identify potential duplicates (same type, similar name)
4. Prepare candidate lists for merge agent

**Acceptance Criteria:**
- [ ] All entities collected across chunks
- [ ] Grouped by entity type
- [ ] Candidates prepared per type
- [ ] Handles empty extractions

**Verification Test:**
```python
# tests/test_entity_grouping.py
from src.pipeline.agents import group_entities_by_type
from src.pipeline.state import Entity

def test_group_by_type():
    entities = [
        Entity(id="1", type="Person", name="John", properties={},
               source_doc="", source_span=(0,0)),
        Entity(id="2", type="Company", name="Acme", properties={},
               source_doc="", source_span=(0,0)),
        Entity(id="3", type="Person", name="Jane", properties={},
               source_doc="", source_span=(0,0)),
    ]
    grouped = group_entities_by_type(entities)

    assert len(grouped["Person"]) == 2
    assert len(grouped["Company"]) == 1
```

---

### Story 7.2: Merge Prompt Design
**Size: S (2-3 hours)**

**Description:** Create prompt for entity merge decisions.

**Tasks:**
1. Create `_merge_prompt` ChatPromptTemplate
2. System: Instructions for identifying duplicates
3. Human: Entity type and list of candidates
4. Specify MergeOutput format
5. Include examples of merge decisions

**Acceptance Criteria:**
- [ ] Clear instructions for duplicate detection
- [ ] Handles property conflicts (keep richest)
- [ ] Produces canonical entity list
- [ ] Includes entity_id_map for remapping

**Verification Test:**
```python
# tests/test_merge_prompt.py
from src.pipeline.agents import _merge_prompt

def test_merge_prompt_formatting():
    messages = _merge_prompt.format_messages(
        entity_type="Person",
        candidates='[{"id": "1", "name": "John"}, {"id": "2", "name": "Johnny"}]'
    )
    assert "Person" in messages[0].content
    assert "John" in messages[1].content
```

---

### Story 7.3: Merge Agent Function
**Size: M (3-4 hours)**

**Description:** Implement the merge_entities function.

**Tasks:**
1. Create `merge_entities(state) -> GraphState`
2. For each entity type, invoke merge prompt
3. Collect canonical entities from all types
4. Build complete entity_id_map (old → canonical)
5. Apply PII redaction to merged properties
6. Update state with MergeOutput

**Acceptance Criteria:**
- [ ] Merges within each entity type
- [ ] Complete entity_id_map built
- [ ] Canonical entities have merged properties
- [ ] Logs merge statistics

**Verification Test:**
```python
# tests/test_merge_entities.py
from src.pipeline.agents import merge_entities

@pytest.mark.integration
def test_merge_entities():
    # Setup state with duplicate entities
    state = {...}  # State with "John" and "Johnny" as Person
    result = merge_entities(state)

    assert result["merged"] is not None
    # Should merge to single canonical Person
    assert len(result["merged"].canonical_entities) < original_count
```

---

### Story 7.4: Relationship Remapping
**Size: S (2 hours)**

**Description:** Update relationship IDs after entity merging.

**Tasks:**
1. Create `remap_relationships(extractions, id_map) -> List[Relationship]`
2. For each relationship, update source_id and target_id
3. Use entity_id_map for lookups
4. Handle missing mappings gracefully

**Acceptance Criteria:**
- [ ] All relationship IDs remapped
- [ ] Uses canonical entity IDs
- [ ] Missing mappings logged as warnings
- [ ] Original relationships preserved if no mapping

**Verification Test:**
```python
# tests/test_remap_relationships.py
from src.pipeline.agents import remap_relationships
from src.pipeline.state import Relationship

def test_remap_relationships():
    rels = [Relationship(type="WORKS_FOR", source_id="old_1",
                         target_id="old_2", properties={},
                         confidence=1.0, rationale="")]
    id_map = {"old_1": "canonical_1", "old_2": "canonical_2"}

    remapped = remap_relationships(rels, id_map)

    assert remapped[0].source_id == "canonical_1"
    assert remapped[0].target_id == "canonical_2"
```

---

### Epic 7 Milestone Checklist
- [ ] All 4 stories completed
- [ ] Entity grouping working
- [ ] Merge agent producing canonical entities
- [ ] Relationship remapping correct
- [ ] ID map complete and accurate
- [ ] `pytest tests/test_merge*.py tests/test_remap*.py` passes

---

## EPIC 8: Relationship Optimization Agent
**Size: M (8-10 hours) | Milestone: Validates and filters relationships**

### Learning Objectives
- Understand relationship quality issues
- Design prompts for semantic validation
- Implement relationship filtering logic
- Handle large relationship sets efficiently

### Story 8.1: Optimization Prompt Design
**Size: S (2-3 hours)**

**Description:** Create prompt for relationship validation.

**Tasks:**
1. Create `_opt_prompt` ChatPromptTemplate
2. System: Role as graph QA auditor
3. Instructions: Remove reversed, vague, invalid relationships
4. Human: Entity types, relationship types, relationship list
5. Specify OptimizeOutput format

**Acceptance Criteria:**
- [ ] Clear validation criteria defined
- [ ] Examples of invalid relationships included
- [ ] Handles semantic mismatches
- [ ] Produces kept/removed lists with rationale

**Verification Test:**
```python
# tests/test_optimize_prompt.py
from src.pipeline.agents import _opt_prompt

def test_optimize_prompt():
    messages = _opt_prompt.format_messages(
        entity_types="Person, Company",
        rel_types="WORKS_FOR, OWNS",
        relationships='[{"type": "WORKS_FOR", ...}]'
    )
    assert "auditor" in messages[0].content.lower()
```

---

### Story 8.2: Relationship Optimization Function
**Size: M (4-5 hours)**

**Description:** Implement the optimize_graph function.

**Tasks:**
1. Create `optimize_graph(state) -> GraphState`
2. Collect all remapped relationships
3. Invoke optimization prompt
4. Parse OptimizeOutput
5. Set final_entities and final_relationships
6. Log kept/removed counts

**Acceptance Criteria:**
- [ ] Filters invalid relationships
- [ ] Keeps valid relationships unchanged
- [ ] Sets final_entities from merged
- [ ] Logs optimization statistics

**Verification Test:**
```python
# tests/test_optimize_graph.py
from src.pipeline.agents import optimize_graph

@pytest.mark.integration
def test_optimize_removes_invalid():
    state = {...}  # State with mixed valid/invalid relationships
    result = optimize_graph(state)

    assert result["optimized"] is not None
    assert len(result["optimized"].kept_relationships) <= original_count
    assert result["final_entities"] is not None
```

---

### Story 8.3: Large Relationship Set Handling
**Size: S (2 hours)**

**Description:** Handle optimization for large relationship counts.

**Tasks:**
1. Batch relationships if count exceeds threshold
2. Process batches sequentially
3. Combine results across batches
4. Consider human review trigger (>100 removed)

**Acceptance Criteria:**
- [ ] Handles hundreds of relationships
- [ ] Batching prevents token limit issues
- [ ] Results combined correctly
- [ ] Human review flag set when appropriate

**Verification Test:**
```python
# tests/test_large_relationship_sets.py
def test_batch_processing():
    # Create state with 200+ relationships
    state = create_large_relationship_state(count=250)
    result = optimize_graph(state)

    # Should process without error
    assert result["optimized"] is not None
```

---

### Epic 8 Milestone Checklist
- [ ] All 3 stories completed
- [ ] Optimization agent filtering correctly
- [ ] Invalid relationships identified and removed
- [ ] Large sets handled via batching
- [ ] Final entities and relationships set
- [ ] `pytest tests/test_optimize*.py` passes

---

## EPIC 9: Neo4j Persistence Layer
**Size: L (12-16 hours) | Milestone: Writes knowledge graphs to Neo4j**

### Learning Objectives
- Understand Neo4j data model and Cypher
- Implement property flattening for Neo4j
- Use MERGE for idempotent writes
- Handle dynamic labels and relationship types

### Story 9.1: Neo4j Connection Wrapper
**Size: S (2-3 hours)**

**Description:** Create a reusable Neo4j connection class.

**Tasks:**
1. Create `src/database/neo4j_connection.py`
2. Implement `Neo4jConnection` class
3. Lazy driver initialization
4. Session management methods
5. Connection testing method

**Acceptance Criteria:**
- [ ] Driver created on first use
- [ ] Sessions properly managed
- [ ] Connection test available
- [ ] Graceful error handling

**Verification Test:**
```python
# tests/test_neo4j_wrapper.py
from src.database.neo4j_connection import Neo4jConnection

def test_connection_lazy_init():
    conn = Neo4jConnection(uri="bolt://localhost:7687",
                           user="neo4j", password="test")
    # Driver not created until first use
    assert conn._driver is None
    conn.test_connection()
    assert conn._driver is not None
```

---

### Story 9.2: Property Flattening
**Size: M (3-4 hours)**

**Description:** Flatten nested properties for Neo4j compatibility.

**Tasks:**
1. Create `flatten_properties(props, prefix) -> Dict`
2. Handle nested dictionaries (prefix with underscore)
3. Convert complex types to JSON strings
4. Handle arrays (keep primitives, stringify complex)

**Acceptance Criteria:**
- [ ] Nested dicts flattened with prefixes
- [ ] Complex values serialized to JSON
- [ ] Primitive arrays preserved
- [ ] Empty/null values handled

**Verification Test:**
```python
# tests/test_property_flattening.py
from src.pipeline.persist import flatten_properties

def test_flatten_nested():
    props = {"name": "John", "address": {"city": "NYC", "zip": "10001"}}
    flat = flatten_properties(props)

    assert flat["name"] == "John"
    assert flat["address_city"] == "NYC"
    assert flat["address_zip"] == "10001"

def test_flatten_complex_array():
    props = {"tags": ["a", "b"], "items": [{"x": 1}]}
    flat = flatten_properties(props)

    assert flat["tags"] == ["a", "b"]  # Primitive array kept
    assert isinstance(flat["items"], str)  # Complex array stringified
```

---

### Story 9.3: Entity Persistence
**Size: M (4-5 hours)**

**Description:** Write entities to Neo4j with dynamic labels.

**Tasks:**
1. Create constraint on `__Entity.id` if not exists
2. Group entities by type
3. Use UNWIND for batch inserts
4. MERGE on entity ID
5. Apply entity type as additional label
6. Flatten and set all properties

**Acceptance Criteria:**
- [ ] Entities created with __Entity label
- [ ] Entity type applied as second label
- [ ] Properties flattened and stored
- [ ] MERGE ensures idempotency
- [ ] Batch processing for efficiency

**Verification Test:**
```python
# tests/test_entity_persistence.py
from src.pipeline.persist import write_entities
from src.pipeline.state import Entity

@pytest.mark.integration
def test_write_entities():
    entities = [
        Entity(id="p1", type="Person", name="John", properties={"age": 30},
               source_doc="", source_span=(0,0))
    ]
    write_entities(entities, driver)

    # Verify in Neo4j
    with driver.session() as session:
        result = session.run("MATCH (n:Person {id: 'p1'}) RETURN n")
        node = result.single()["n"]
        assert node["name"] == "John"
```

---

### Story 9.4: Relationship Persistence
**Size: M (3-4 hours)**

**Description:** Write relationships to Neo4j.

**Tasks:**
1. Group relationships by type
2. Sanitize relationship type names
3. Match source and target by ID
4. MERGE relationship with properties
5. Handle missing source/target gracefully

**Acceptance Criteria:**
- [ ] Relationships created with correct types
- [ ] Properties stored on relationships
- [ ] Missing endpoints logged as warnings
- [ ] Batch processing for efficiency

**Verification Test:**
```python
# tests/test_relationship_persistence.py
from src.pipeline.persist import write_relationships
from src.pipeline.state import Relationship

@pytest.mark.integration
def test_write_relationships():
    # Assumes entities p1 and c1 exist
    rels = [
        Relationship(type="WORKS_FOR", source_id="p1", target_id="c1",
                     properties={"since": "2020"}, confidence=0.9, rationale="")
    ]
    write_relationships(rels, driver)

    with driver.session() as session:
        result = session.run("""
            MATCH (p:Person)-[r:WORKS_FOR]->(c:Company)
            RETURN r
        """)
        rel = result.single()["r"]
        assert rel["since"] == "2020"
```

---

### Story 9.5: Complete Write Pipeline
**Size: S (2 hours)**

**Description:** Combine entity and relationship persistence.

**Tasks:**
1. Create `write_to_neo4j(uri, user, pwd, entities, rels, db)`
2. Bootstrap constraints
3. Write entities first
4. Write relationships second
5. Log success with counts

**Acceptance Criteria:**
- [ ] Single function for complete persistence
- [ ] Order: constraints → entities → relationships
- [ ] Transaction handling
- [ ] Success logging

**Verification Test:**
```python
# tests/test_complete_persistence.py
from src.pipeline.persist import write_to_neo4j

@pytest.mark.integration
def test_write_to_neo4j():
    entities = [...]
    relationships = [...]

    write_to_neo4j(URI, USER, PWD, entities, relationships, DATABASE)

    # Verify counts in Neo4j
    with driver.session() as session:
        entity_count = session.run("MATCH (n:__Entity) RETURN count(n)").single()[0]
        assert entity_count == len(entities)
```

---

### Epic 9 Milestone Checklist
- [ ] All 5 stories completed
- [ ] Neo4j connection wrapper working
- [ ] Property flattening handles all cases
- [ ] Entities persisted with dynamic labels
- [ ] Relationships persisted correctly
- [ ] Complete pipeline tested
- [ ] `pytest tests/test_persist*.py tests/test_neo4j*.py` passes

---

## EPIC 10: LangGraph Orchestration
**Size: XL (20-24 hours) | Milestone: Full extraction pipeline working end-to-end**

### Learning Objectives
- Master LangGraph StateGraph concepts
- Implement multi-step workflow with state passing
- Add checkpointing for resumability
- Connect all agents into cohesive pipeline

### Story 10.1: StateGraph Setup
**Size: S (2-3 hours)**

**Description:** Create the basic LangGraph StateGraph structure.

**Tasks:**
1. Create `src/pipeline/graph_orchestrator.py`
2. Import StateGraph from langgraph
3. Define graph with GraphState as state type
4. Add placeholder nodes
5. Define edges between nodes

**Acceptance Criteria:**
- [ ] StateGraph compiles without error
- [ ] All nodes defined (analyze, extract, merge, optimize, write)
- [ ] Edges connect nodes in correct order
- [ ] START and END points defined

**Verification Test:**
```python
# tests/test_orchestrator_build.py
from src.pipeline.graph_orchestrator import build_graph

def test_graph_builds():
    graph = build_graph()
    assert graph is not None
    # Verify it compiles
    compiled = graph.compile()
    assert compiled is not None
```

---

### Story 10.2: Node Implementation - Analyze
**Size: S (2 hours)**

**Description:** Implement the analysis node wrapper.

**Tasks:**
1. Create `node_analyze(state) -> GraphState`
2. Call `analyze_schema()` from agents
3. Log entity/relationship type counts
4. Handle errors and add to state["errors"]

**Acceptance Criteria:**
- [ ] Wraps analyze_schema correctly
- [ ] Updates state with analyzed_schema
- [ ] Errors captured in state
- [ ] Logging at appropriate level

**Verification Test:**
```python
# tests/test_node_analyze.py
from src.pipeline.graph_orchestrator import node_analyze
from src.pipeline.state import init_state

def test_node_analyze():
    state = init_state(research_focus="Test", docs=[{"id": "t", "text": "..."}])
    result = node_analyze(state)

    assert "analyzed_schema" in result
    assert result["errors"] == []
```

---

### Story 10.3: Node Implementation - Extract, Merge, Optimize
**Size: M (4-5 hours)**

**Description:** Implement remaining agent node wrappers.

**Tasks:**
1. `node_extract(state)` - calls parallel extraction
2. `node_merge(state)` - calls merge_entities
3. `node_optimize(state)` - calls optimize_graph
4. Each node logs statistics
5. Error handling for each

**Acceptance Criteria:**
- [ ] Each node wraps corresponding agent function
- [ ] State updated correctly after each
- [ ] Errors accumulated
- [ ] Statistics logged

**Verification Test:**
```python
# tests/test_agent_nodes.py
def test_node_extract():
    state = {...}  # With analyzed_schema and chunks
    result = node_extract(state)
    assert "extractions" in result

def test_node_merge():
    state = {...}  # With extractions
    result = node_merge(state)
    assert "merged" in result

def test_node_optimize():
    state = {...}  # With merged
    result = node_optimize(state)
    assert "final_entities" in result
```

---

### Story 10.4: Node Implementation - Human Review
**Size: M (3-4 hours)**

**Description:** Implement conditional human-in-the-loop node.

**Tasks:**
1. `node_human_review(state)` - checks if review needed
2. Condition: removed_relationships >= 100
3. Write context to `data/hil_info.json`
4. Poll `data/hil_approval.json` for approval
5. Timeout after 10 minutes
6. Log review status

**Acceptance Criteria:**
- [ ] Triggers only when threshold met
- [ ] Writes context file for UI
- [ ] Polls for approval file
- [ ] Timeout with error logging
- [ ] Continues on approval

**Verification Test:**
```python
# tests/test_human_review.py
from src.pipeline.graph_orchestrator import node_human_review

def test_human_review_skipped_below_threshold():
    state = {...}  # With < 100 removed relationships
    result = node_human_review(state)
    # Should pass through unchanged
    assert result == state

def test_human_review_triggered():
    state = {...}  # With >= 100 removed relationships
    # Would need to mock file I/O
```

---

### Story 10.5: Node Implementation - Write
**Size: S (2 hours)**

**Description:** Implement the persistence node.

**Tasks:**
1. `node_write(state)` - calls write_to_neo4j
2. Uses final_entities and final_relationships
3. Gets connection info from config
4. Logs success with counts

**Acceptance Criteria:**
- [ ] Calls persistence layer correctly
- [ ] Uses config for connection
- [ ] Logs entity/relationship counts
- [ ] Handles errors gracefully

**Verification Test:**
```python
# tests/test_node_write.py
from src.pipeline.graph_orchestrator import node_write

@pytest.mark.integration
def test_node_write():
    state = {...}  # With final_entities and final_relationships
    result = node_write(state)
    # Verify in Neo4j that data was written
```

---

### Story 10.6: Graph Compilation and Checkpointing
**Size: M (4-5 hours)**

**Description:** Compile graph with checkpointing support.

**Tasks:**
1. Create `build_graph()` function
2. Add all nodes and edges
3. Configure MemorySaver as default checkpointer
4. Optional: PostgresSaver for persistence
5. Return compiled graph

**Acceptance Criteria:**
- [ ] Graph compiles successfully
- [ ] MemorySaver works for basic runs
- [ ] PostgresSaver configurable
- [ ] Checkpoints created at each node

**Verification Test:**
```python
# tests/test_checkpointing.py
from src.pipeline.graph_orchestrator import build_graph

def test_graph_with_checkpointing():
    graph = build_graph(checkpointer="memory")
    compiled = graph.compile()

    # Run partial execution
    state = init_state(...)
    result = compiled.invoke(state, config={"thread_id": "test"})
    assert result is not None
```

---

### Story 10.7: End-to-End Pipeline Execution
**Size: M (4-5 hours)**

**Description:** Create the main pipeline runner.

**Tasks:**
1. Create `run_pipeline(doc_path, research_focus) -> GraphState`
2. Load and chunk document
3. Initialize state
4. Build and invoke graph
5. Return final state
6. Report statistics (entities, relationships, errors)

**Acceptance Criteria:**
- [ ] Single function runs entire pipeline
- [ ] Returns complete state
- [ ] Statistics reported
- [ ] Errors collected and logged

**Verification Test:**
```python
# tests/test_e2e_pipeline.py
from src.pipeline.graph_orchestrator import run_pipeline

@pytest.mark.integration
def test_full_pipeline():
    result = run_pipeline(
        doc_path="data/sample_content.txt",
        research_focus="Extract key entities"
    )

    assert len(result["final_entities"]) > 0
    assert len(result["final_relationships"]) >= 0
    assert len(result["errors"]) == 0
```

---

### Epic 10 Milestone Checklist
- [ ] All 7 stories completed
- [ ] StateGraph compiles and runs
- [ ] All agent nodes implemented
- [ ] Human review conditional working
- [ ] Persistence node writing to Neo4j
- [ ] Checkpointing functional
- [ ] End-to-end pipeline tested
- [ ] `pytest tests/test_orchestrator*.py tests/test_e2e*.py` passes

**🎉 MAJOR MILESTONE: At this point, the core extraction pipeline is complete!**

---

## EPIC 11: Guardrails & Security
**Size: M (8-10 hours) | Milestone: PII redaction, schema filtering, budget enforcement**

### Learning Objectives
- Implement PII detection and redaction patterns
- Build schema allowlist filtering
- Create thread-safe budget tracking
- Validate Cypher queries for safety

### Story 11.1: PII Redaction
**Size: M (3-4 hours)**

**Description:** Detect and redact personally identifiable information.

**Tasks:**
1. Create `src/pipeline/guardrails.py`
2. Implement `redact_pii(properties: Dict) -> Dict`
3. Detect patterns: emails, phone numbers, credit cards, IDs
4. Replace with `[REDACTED]`
5. Integrate into extraction and merge agents

**Acceptance Criteria:**
- [ ] Email addresses redacted
- [ ] Phone numbers (10+ digits) redacted
- [ ] Credit card patterns redacted
- [ ] Custom ID patterns configurable
- [ ] Original properties unchanged (returns copy)

**Verification Test:**
```python
# tests/test_guardrails.py
from src.pipeline.guardrails import redact_pii

def test_redact_email():
    props = {"email": "john@example.com", "name": "John"}
    result = redact_pii(props)
    assert result["email"] == "[REDACTED]"
    assert result["name"] == "John"

def test_redact_phone():
    props = {"phone": "555-123-4567"}
    result = redact_pii(props)
    assert "[REDACTED]" in result["phone"]

def test_redact_credit_card():
    props = {"card": "4111111111111111"}
    result = redact_pii(props)
    assert result["card"] == "[REDACTED]"
```

---

### Story 11.2: Schema Allowlist
**Size: S (2-3 hours)**

**Description:** Filter entity/relationship types against allowlists.

**Tasks:**
1. Implement `load_allowlist(env_key) -> List[str]`
2. Implement `enforce_schema_allowlist(entity_types, rel_types)`
3. Read from ALLOWED_NODE_TYPES, ALLOWED_REL_TYPES env vars
4. Case-insensitive matching with sanitization
5. Empty list = allow all

**Acceptance Criteria:**
- [ ] Loads comma-separated allowlist from env
- [ ] Filters to only allowed types
- [ ] Case-insensitive matching
- [ ] Empty allowlist permits all types

**Verification Test:**
```python
# tests/test_schema_allowlist.py
from src.pipeline.guardrails import enforce_schema_allowlist

def test_allowlist_filters(monkeypatch):
    monkeypatch.setenv("ALLOWED_NODE_TYPES", "Person,Company")

    entity_types = [
        EntityType(name="Person", description=""),
        EntityType(name="Animal", description=""),
    ]
    filtered, _ = enforce_schema_allowlist(entity_types, [])

    assert len(filtered) == 1
    assert filtered[0].name == "Person"

def test_empty_allowlist_permits_all(monkeypatch):
    monkeypatch.setenv("ALLOWED_NODE_TYPES", "")
    entity_types = [EntityType(name="Anything", description="")]
    filtered, _ = enforce_schema_allowlist(entity_types, [])
    assert len(filtered) == 1
```

---

### Story 11.3: Token Budget Management
**Size: M (3-4 hours)**

**Description:** Track and enforce token usage limits.

**Tasks:**
1. Create `src/pipeline/budget.py`
2. Implement `Budget` dataclass with limits
3. Thread-safe `account(input_tokens, output_tokens)` method
4. Raise `RuntimeError` when limits exceeded
5. `usage` property for current stats

**Acceptance Criteria:**
- [ ] Tracks input and output tokens separately
- [ ] Enforces max_input, max_output, max_total limits
- [ ] Thread-safe with locking
- [ ] Clear error message on limit exceeded

**Verification Test:**
```python
# tests/test_budget.py
from src.pipeline.budget import Budget
import pytest

def test_budget_tracking():
    budget = Budget(max_input=1000, max_output=500, max_total=1200)
    budget.account(100, 50)
    assert budget.usage["input"] == 100
    assert budget.usage["output"] == 50

def test_budget_enforcement():
    budget = Budget(max_input=100, max_output=100, max_total=150)
    with pytest.raises(RuntimeError):
        budget.account(200, 0)  # Exceeds input limit

def test_budget_thread_safety():
    import threading
    budget = Budget(max_input=10000, max_output=10000, max_total=20000)

    def add_tokens():
        for _ in range(100):
            budget.account(10, 5)

    threads = [threading.Thread(target=add_tokens) for _ in range(10)]
    for t in threads: t.start()
    for t in threads: t.join()

    assert budget.usage["input"] == 10000
```

---

### Story 11.4: Cypher Query Validation
**Size: S (2 hours)**

**Description:** Validate Cypher queries are read-only.

**Tasks:**
1. Implement `validate_cypher_readonly(query) -> Tuple[bool, str]`
2. Block: MERGE, CREATE, DELETE, SET, REMOVE, LOAD CSV
3. Block: CALL db.* procedures
4. Return validation result and error message

**Acceptance Criteria:**
- [ ] MATCH queries pass
- [ ] Write operations blocked
- [ ] Dangerous procedures blocked
- [ ] Clear error messages

**Verification Test:**
```python
# tests/test_cypher_validation.py
from src.pipeline.guardrails import validate_cypher_readonly

def test_match_allowed():
    valid, msg = validate_cypher_readonly("MATCH (n) RETURN n")
    assert valid is True

def test_merge_blocked():
    valid, msg = validate_cypher_readonly("MERGE (n:Person {name: 'John'})")
    assert valid is False
    assert "MERGE" in msg

def test_delete_blocked():
    valid, msg = validate_cypher_readonly("MATCH (n) DELETE n")
    assert valid is False
```

---

### Epic 11 Milestone Checklist
- [ ] All 4 stories completed
- [ ] PII redaction integrated into agents
- [ ] Schema allowlist filtering working
- [ ] Budget tracking and enforcement tested
- [ ] Cypher validation ready for chat interface
- [ ] `pytest tests/test_guardrails.py tests/test_budget.py` passes

---

## EPIC 12: Query & Chat Interface
**Size: L (12-16 hours) | Milestone: Natural language to Cypher query interface**

### Learning Objectives
- Use GraphCypherQAChain for NL→Cypher
- Design effective Cypher generation prompts
- Handle query errors gracefully
- Provide helpful database context

### Story 12.1: Neo4j Graph Schema Introspection
**Size: S (2-3 hours)**

**Description:** Extract graph schema for LLM context.

**Tasks:**
1. Query Neo4j for node labels and counts
2. Query for relationship types and counts
3. Sample properties from each label
4. Format as schema string for prompts

**Acceptance Criteria:**
- [ ] Lists all node labels with counts
- [ ] Lists all relationship types with counts
- [ ] Samples properties per type
- [ ] Formatted for LLM consumption

**Verification Test:**
```python
# tests/test_schema_introspection.py
from src.cli.chat_cypher import get_graph_schema

@pytest.mark.integration
def test_schema_introspection():
    schema = get_graph_schema(driver)
    assert "Node labels" in schema or len(schema) > 0
```

---

### Story 12.2: Cypher Generation Prompt
**Size: M (3-4 hours)**

**Description:** Design prompt for NL→Cypher generation.

**Tasks:**
1. Create custom Cypher prompt template
2. Include schema context
3. Specify __Entity label convention
4. Add examples of good Cypher patterns
5. Warn against size() on nodes, complex aggregations

**Acceptance Criteria:**
- [ ] Schema included in prompt
- [ ] __Entity convention documented
- [ ] Common patterns exemplified
- [ ] Known gotchas warned

**Verification Test:**
```python
# tests/test_cypher_prompt.py
from src.cli.chat_cypher import CYPHER_GENERATION_PROMPT

def test_prompt_includes_schema_placeholder():
    assert "{schema}" in CYPHER_GENERATION_PROMPT

def test_prompt_mentions_entity_label():
    assert "__Entity" in CYPHER_GENERATION_PROMPT
```

---

### Story 12.3: GraphCypherQAChain Setup
**Size: M (4-5 hours)**

**Description:** Configure LangChain's Cypher QA chain.

**Tasks:**
1. Create `chat_with_graph(question, driver) -> str`
2. Use GraphCypherQAChain.from_llm()
3. Configure with custom prompt
4. Enable intermediate step logging
5. Integrate Cypher validation before execution

**Acceptance Criteria:**
- [ ] Generates Cypher from natural language
- [ ] Executes query against Neo4j
- [ ] Returns natural language answer
- [ ] Logs generated Cypher for debugging

**Verification Test:**
```python
# tests/test_chat_cypher.py
from src.cli.chat_cypher import chat_with_graph

@pytest.mark.integration
def test_chat_simple_question():
    # Assumes graph has data
    answer = chat_with_graph("How many entities are there?", driver)
    assert answer is not None
    assert len(answer) > 0
```

---

### Story 12.4: Interactive CLI Chat
**Size: M (3-4 hours)**

**Description:** Create interactive chat loop in main.py.

**Tasks:**
1. Add chat option to main menu
2. Display database overview at start
3. Generate example questions from schema
4. Loop: prompt → answer → continue
5. Handle errors gracefully

**Acceptance Criteria:**
- [ ] Menu option for chat
- [ ] Shows database stats on entry
- [ ] Suggests example questions
- [ ] Graceful error handling

**Verification Test:**
```python
# Manual testing via main.py
# Verify: Option 2 starts chat, shows stats, accepts questions
```

---

### Epic 12 Milestone Checklist
- [ ] All 4 stories completed
- [ ] Schema introspection working
- [ ] NL→Cypher generation functional
- [ ] Chat loop integrated into main.py
- [ ] Error handling tested
- [ ] `pytest tests/test_chat*.py` passes

---

## EPIC 13: Human-in-the-Loop UI
**Size: M (8-10 hours) | Milestone: Streamlit approval interface**

### Learning Objectives
- Build simple web UIs with Streamlit
- Implement file-based communication pattern
- Design approval workflows
- Handle async pipeline coordination

### Story 13.1: HIL Information Display
**Size: S (2-3 hours)**

**Description:** Display context for human review.

**Tasks:**
1. Create `src/cli/hil_app.py`
2. Read context from `data/hil_info.json`
3. Display removed relationship count
4. Show sample of removed relationships
5. Display removal rationales

**Acceptance Criteria:**
- [ ] Reads hil_info.json on load
- [ ] Shows count of removed relationships
- [ ] Displays first 5 samples
- [ ] Shows rationale text

**Verification Test:**
```python
# tests/test_hil_display.py
# Create test hil_info.json, verify Streamlit loads it
```

---

### Story 13.2: Approval Button and File
**Size: S (2-3 hours)**

**Description:** Implement approval mechanism.

**Tasks:**
1. Add "Approve and Resume" button
2. On click: write `{"approve": true}` to hil_approval.json
3. Display confirmation message
4. Clear info file after approval

**Acceptance Criteria:**
- [ ] Button visible and clickable
- [ ] Writes approval file on click
- [ ] Shows success message
- [ ] Clears context after approval

**Verification Test:**
```python
# Manual Streamlit testing
# Verify button creates approval file
```

---

### Story 13.3: Streamlit App Configuration
**Size: S (2 hours)**

**Description:** Configure Streamlit app settings.

**Tasks:**
1. Set page title and layout
2. Add auto-refresh for waiting state
3. Style with appropriate headers
4. Handle missing info file gracefully

**Acceptance Criteria:**
- [ ] Clean, simple interface
- [ ] Handles missing files gracefully
- [ ] Auto-refreshes to check for new info
- [ ] Mobile-friendly layout

**Verification Test:**
```bash
streamlit run src/cli/hil_app.py
# Verify UI loads, handles missing files
```

---

### Story 13.4: Pipeline Integration
**Size: M (3-4 hours)**

**Description:** Connect HIL UI to pipeline orchestrator.

**Tasks:**
1. In node_human_review: write hil_info.json
2. Poll for hil_approval.json (1s interval, 10min timeout)
3. On approval: clear files and continue
4. On timeout: log error and continue anyway
5. Document workflow in README

**Acceptance Criteria:**
- [ ] Pipeline writes info file
- [ ] Polls for approval correctly
- [ ] Timeout handled gracefully
- [ ] Files cleaned up after use

**Verification Test:**
```python
# tests/test_hil_integration.py
def test_hil_file_communication():
    # Write info file
    # Simulate approval file creation
    # Verify pipeline continues
```

---

### Epic 13 Milestone Checklist
- [ ] All 4 stories completed
- [ ] Streamlit app runs and displays info
- [ ] Approval creates correct file
- [ ] Pipeline integration working
- [ ] Timeout handling tested
- [ ] End-to-end HIL flow verified

---

## EPIC 14: Observability & Evaluation
**Size: M (8-10 hours) | Milestone: LangSmith integration for tracing and evaluation**

### Learning Objectives
- Integrate LangSmith for LLM tracing
- Implement online evaluation for chat
- Create custom feedback mechanisms
- Monitor token usage and performance

### Story 14.1: LangSmith Tracing Setup
**Size: S (2-3 hours)**

**Description:** Enable LangSmith tracing for all LLM calls.

**Tasks:**
1. Configure LANGCHAIN_TRACING_V2=true
2. Set LANGSMITH_API_KEY
3. Set LANGCHAIN_PROJECT name
4. Verify traces appear in dashboard

**Acceptance Criteria:**
- [ ] Environment variables configured
- [ ] Traces visible in LangSmith
- [ ] Project name correct
- [ ] Token usage tracked

**Verification Test:**
```python
# Run pipeline, verify traces at smith.langchain.com
```

---

### Story 14.2: Online Chat Evaluation
**Size: M (4-5 hours)**

**Description:** Implement automatic evaluation for chat responses.

**Tasks:**
1. Create `src/evals/online_chat_eval.py`
2. After each chat response, evaluate quality
3. Use LLM-as-judge for relevance/accuracy
4. Submit feedback to LangSmith run

**Acceptance Criteria:**
- [ ] Evaluation runs after each chat
- [ ] Feedback attached to LangSmith run
- [ ] Quality scores tracked
- [ ] Can be disabled via config

**Verification Test:**
```python
# tests/test_online_eval.py
from src.evals.online_chat_eval import evaluate_response

def test_evaluate_response():
    score = evaluate_response(
        question="Who is the CEO?",
        answer="John Doe is the CEO of Acme Corp.",
        context="John Doe was appointed CEO in 2020..."
    )
    assert 0 <= score <= 1
```

---

### Story 14.3: Custom Metrics Logging
**Size: S (2-3 hours)**

**Description:** Log custom metrics for monitoring.

**Tasks:**
1. Log entity/relationship counts per run
2. Log extraction time per chunk
3. Log merge reduction ratios
4. Log optimization filter rates

**Acceptance Criteria:**
- [ ] Metrics logged to structured format
- [ ] Visible in LangSmith metadata
- [ ] Can aggregate across runs
- [ ] Performance bottlenecks identifiable

**Verification Test:**
```python
# Run pipeline, verify metrics in logs and LangSmith
```

---

### Epic 14 Milestone Checklist
- [ ] All 3 stories completed
- [ ] LangSmith tracing working
- [ ] Chat evaluation functional
- [ ] Custom metrics logged
- [ ] Dashboard shows run history
- [ ] Performance metrics trackable

---

## EPIC 15: Containerization & Deployment
**Size: L (12-16 hours) | Milestone: Full Docker Compose stack**

### Learning Objectives
- Write production Dockerfiles
- Compose multi-service applications
- Configure service dependencies
- Manage secrets and volumes

### Story 15.1: Application Dockerfile
**Size: M (3-4 hours)**

**Description:** Create Dockerfile for the main application.

**Tasks:**
1. Base image: python:3.11-slim
2. Install system dependencies (libmagic1)
3. Copy and install requirements
4. Copy source code
5. Set appropriate entrypoint

**Acceptance Criteria:**
- [ ] Builds successfully
- [ ] Image size reasonable (<1GB)
- [ ] All dependencies included
- [ ] Runs without errors

**Verification Test:**
```bash
docker build -t graph-rag .
docker run graph-rag python -c "import src"
```

---

### Story 15.2: Neo4j Service Configuration
**Size: S (2-3 hours)**

**Description:** Configure Neo4j in Docker Compose.

**Tasks:**
1. Use neo4j:5.25 image
2. Configure APOC and GDS plugins
3. Set up authentication
4. Configure volume for persistence
5. Expose ports 7474, 7687

**Acceptance Criteria:**
- [ ] Neo4j starts successfully
- [ ] APOC available
- [ ] Data persisted across restarts
- [ ] Browser accessible

**Verification Test:**
```bash
docker-compose up neo4j
# Access http://localhost:7474
```

---

### Story 15.3: PostgreSQL Service
**Size: S (2 hours)**

**Description:** Add PostgreSQL for checkpointing.

**Tasks:**
1. Use postgres:16 image
2. Configure database and credentials
3. Set up volume for persistence
4. Expose port 5432

**Acceptance Criteria:**
- [ ] PostgreSQL starts successfully
- [ ] Database created
- [ ] Accessible from app container

**Verification Test:**
```bash
docker-compose up postgres
psql -h localhost -U postgres -d agentic_graph_rag
```

---

### Story 15.4: Multi-Service Compose File
**Size: M (4-5 hours)**

**Description:** Create complete docker-compose.yml.

**Tasks:**
1. Define all services: neo4j, postgres, app, hil, jupyter
2. Configure dependencies (depends_on)
3. Set up networking
4. Mount volumes for data
5. Configure environment from .env

**Acceptance Criteria:**
- [ ] All services start together
- [ ] Dependencies respected
- [ ] Volumes persist data
- [ ] Environment loaded correctly

**Verification Test:**
```bash
docker-compose up -d
docker-compose ps  # All services running
```

---

### Story 15.5: Bootstrap Scripts
**Size: S (2 hours)**

**Description:** Create database initialization scripts.

**Tasks:**
1. Create `devops/neo4j_bootstrap.cypher`
2. Add constraints and indexes
3. Create read-only user for chat
4. Document initialization steps

**Acceptance Criteria:**
- [ ] Constraints created on startup
- [ ] Read-only user available
- [ ] Script idempotent
- [ ] Documentation complete

**Verification Test:**
```bash
# Run bootstrap script
cat devops/neo4j_bootstrap.cypher | cypher-shell
```

---

### Epic 15 Milestone Checklist
- [ ] All 5 stories completed
- [ ] Dockerfile builds and runs
- [ ] All services compose correctly
- [ ] Data persists across restarts
- [ ] Bootstrap scripts work
- [ ] `docker-compose up` brings up full stack

---

## EPIC 16: Advanced Analytics & Graph Algorithms
**Size: L (12-16 hours) | Milestone: Jupyter notebooks with graph algorithms**

### Learning Objectives
- Use Neo4j Graph Data Science (GDS) library
- Implement PageRank for entity importance
- Perform community detection
- Build link prediction models

### Story 16.1: Jupyter Environment Setup
**Size: S (2-3 hours)**

**Description:** Configure Jupyter for graph analysis.

**Tasks:**
1. Add JupyterLab to Docker Compose
2. Mount notebooks directory
3. Install GDS Python client
4. Connect to Neo4j from notebooks

**Acceptance Criteria:**
- [ ] JupyterLab accessible at localhost:8888
- [ ] Notebooks directory mounted
- [ ] Can connect to Neo4j
- [ ] GDS library available

**Verification Test:**
```python
# In Jupyter notebook
from neo4j import GraphDatabase
driver = GraphDatabase.driver("bolt://neo4j:7687", auth=("neo4j", "password"))
# Verify connection
```

---

### Story 16.2: PageRank Analysis
**Size: M (3-4 hours)**

**Description:** Create PageRank notebook for entity importance.

**Tasks:**
1. Create `notebooks/pagerank.ipynb`
2. Project graph to GDS
3. Run PageRank algorithm
4. Visualize top entities
5. Write scores back to Neo4j

**Acceptance Criteria:**
- [ ] Graph projected successfully
- [ ] PageRank scores computed
- [ ] Top entities identified
- [ ] Results persisted

**Verification Test:**
```python
# Run notebook cells
# Verify pagerank property on nodes
MATCH (n:__Entity) WHERE n.pagerank IS NOT NULL RETURN n LIMIT 5
```

---

### Story 16.3: Community Detection
**Size: M (3-4 hours)**

**Description:** Create community detection notebook.

**Tasks:**
1. Create `notebooks/community.ipynb`
2. Run Louvain community detection
3. Visualize communities
4. Analyze community composition
5. Write community IDs to nodes

**Acceptance Criteria:**
- [ ] Communities detected
- [ ] Visualization created
- [ ] Community stats computed
- [ ] Results persisted to Neo4j

**Verification Test:**
```python
# Run notebook cells
# Verify community property
MATCH (n:__Entity) RETURN n.community, count(*) ORDER BY count(*) DESC
```

---

### Story 16.4: Link Prediction
**Size: M (4-5 hours)**

**Description:** Create link prediction notebook.

**Tasks:**
1. Create `notebooks/link_prediction.ipynb`
2. Split existing relationships into train/test
3. Train link prediction model
4. Evaluate predictions
5. Suggest new relationships

**Acceptance Criteria:**
- [ ] Train/test split implemented
- [ ] Model trained successfully
- [ ] Accuracy metrics computed
- [ ] New links suggested

**Verification Test:**
```python
# Run notebook cells
# Verify predictions output
```

---

### Epic 16 Milestone Checklist
- [ ] All 4 stories completed
- [ ] Jupyter environment working
- [ ] PageRank analysis complete
- [ ] Community detection working
- [ ] Link prediction functional
- [ ] All notebooks executable end-to-end

**🎉 PROJECT COMPLETE: Full production-grade Agentic Graph RAG system built!**

---

## Appendix A: Dependency Installation Order

Install dependencies in this order as you progress through Epics:

```bash
# Epic 1-2: Foundation
pip install python-dotenv pytest neo4j pypdf langchain-text-splitters chonkie

# Epic 3-4: State & LLM
pip install pydantic langchain langchain-ollama langchain-cerebras tenacity

# Epic 5-8: Agents
pip install langgraph rapidfuzz

# Epic 9-10: Persistence & Orchestration
pip install langchain-neo4j langgraph-checkpoint-postgres

# Epic 11-14: Production Features
pip install streamlit

# Epic 15-16: Deployment & Analytics
# Docker only - no additional pip installs
```

---

## Appendix B: Recommended Learning Resources

### Graph Databases
- Neo4j GraphAcademy (free courses)
- "Graph Databases" by Robinson, Webber, Eifrem

### LangChain/LangGraph
- LangChain documentation
- LangGraph tutorials
- DeepLearning.AI LangChain courses

### Pydantic
- Pydantic V2 documentation
- "Robust Python" by Patrick Viafore

### Docker
- Docker official documentation
- "Docker Deep Dive" by Nigel Poulton

---

## Appendix C: Checkpoint Summary

| After Epic | You Can... |
|------------|-----------|
| 1 | Run tests, connect to Neo4j |
| 2 | Load and chunk documents |
| 3 | Validate data with Pydantic |
| 4 | Call LLMs with structured output |
| 5 | Auto-generate schemas from docs |
| 6 | Extract entities from chunks |
| 7 | Merge duplicate entities |
| 8 | Filter invalid relationships |
| 9 | Persist graphs to Neo4j |
| 10 | **Run full extraction pipeline** |
| 11 | Protect against PII, budget overruns |
| 12 | Query graph with natural language |
| 13 | Approve changes via web UI |
| 14 | Monitor with LangSmith |
| 15 | Deploy with Docker |
| 16 | **Analyze graphs with algorithms** |

---

*Document generated for learning purposes. Estimated total: 280-350 hours over 4-6 months.*
