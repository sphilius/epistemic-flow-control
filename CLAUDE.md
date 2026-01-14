# CLAUDE.md - AI Assistant Guide for Epistemic Flow Control

This document provides guidance for AI assistants (including Claude) working with this codebase.

---

## Project Overview

**Epistemic Flow Control** is a human-gated probabilistic intelligence system. It processes information through a pipeline where:
1. Events come in as ground truth
2. Patterns are extracted via LLM + human validation
3. Predictions flow through human review gates
4. Outcomes calibrate confidence over time

Think of it as: **LLM proposes → Human disposes → System learns**.

---

## Quick Reference

### Directory Structure
```
core/           → Domain logic (events, patterns, extraction)
gates/          → Human review workflow
validation/     → Calibration from outcomes
training/       → Training data collection
llm/            → LLM client, retry, rate limiting, JSON parsing
tests/          → Integration tests
test_data/      → SQLite test databases
```

### Key Files
| File | Purpose |
|------|---------|
| `unified_system.py` | Main entry point, integrates all components |
| `core/event_store.py` | Ground truth event storage |
| `core/pattern_extractor.py` | LLM-based pattern extraction |
| `core/pattern_database.py` | Bayesian pattern weights + decay |
| `gates/review_gate.py` | Human approval workflow |
| `validation/calibration_engine.py` | Outcome tracking, calibration |
| `llm/client.py` | Unified LLM client |
| `llm/json_parser.py` | Robust JSON parsing |

### Running the System
```bash
# Demo workflow
python live_test.py

# Verify calculations
python verify_system.py

# CLI operations
python unified_system.py --domain judicial status
python unified_system.py health
python unified_system.py calibrate
python unified_system.py decay
python unified_system.py training
```

---

## Development Workflows

### Adding a New Event
```python
from unified_system import EpistemicFlowControl, SystemConfig

system = EpistemicFlowControl(SystemConfig(db_dir="./data", domain="judicial"))

result = system.ingest_event(
    what="Description of what happened",
    who=["Person 1", "Person 2"],
    when=datetime.now(),
    where="Location",
    source_id="source_name",
    raw_text="Original text...",
    event_type="ruling"
)
```

### Making a Prediction
```python
prediction = system.make_prediction(
    prediction_type="ruling",
    predicted_value="What will happen",
    context={"key": "value"},
    source_patterns=["pat_xxx", "pat_yyy"],  # Pattern IDs
    stakes="high"  # low, medium, high
)
# Returns: prediction_id, raw_confidence, calibrated_confidence, gate_decision
```

### Recording Outcomes
```python
system.record_prediction_outcome(
    prediction_id="pred_xxx",
    actual_value="What actually happened",
    was_correct=True,
    notes="Optional notes"
)
```

### Using the LLM Client Directly
```python
from llm import UnifiedLLMClient, LLMClientConfig

client = UnifiedLLMClient(LLMClientConfig(
    model="claude-sonnet-4-20250514",
    rate_limit_enabled=True,
))

# Simple completion
result = await client.complete("Your prompt here")

# JSON completion with parsing
result = await client.complete_json(
    prompt="Extract data from...",
    system_prompt="You are a...",
    expected_fields=["field1", "field2"],
)
if result.success:
    data = result.data
```

---

## Code Conventions

### Python Style
- **Python 3.8+** compatibility
- **Type hints** used throughout
- **Dataclasses** for structured data
- **Async/await** for LLM operations
- **SQLite** for persistence (via sqlite3)

### Naming Conventions
- `event_id`, `pattern_id`, `prediction_id` - Entity identifiers (format: `{type}_{timestamp}_{random}`)
- `*_store`, `*_database`, `*_engine` - Storage/computation classes
- `*_config` - Configuration dataclasses
- `*_result`, `*_status` - Return value types

### Error Handling
- LLM errors: Caught and logged, with fallback to rule-based extraction
- Database errors: Generally allowed to propagate
- Validation errors: Return False or empty results rather than raising

### Logging
```python
import logging
logger = logging.getLogger(__name__)

logger.debug("Detailed info")
logger.info("General info")
logger.warning("Non-fatal issues")
logger.error("Errors")
logger.exception("Errors with traceback")
```

---

## Key Algorithms

### Bayesian Weight Update
Location: `core/pattern_database.py:bayesian_update()`

```python
def bayesian_update(prior_mean, prior_strength, observed_successes, observed_total):
    prior_alpha = prior_mean * prior_strength
    prior_beta = (1 - prior_mean) * prior_strength
    posterior_alpha = prior_alpha + observed_successes
    posterior_beta = prior_beta + (observed_total - observed_successes)
    posterior_strength = posterior_alpha + posterior_beta
    posterior_mean = posterior_alpha / posterior_strength
    return posterior_mean, posterior_strength
```

Default priors: `mean=0.5, strength=2`

### Temporal Decay
Location: `core/pattern_database.py:temporal_decay()`

```python
def temporal_decay(weight, days_since_observation, half_life_days=180.0):
    decay_factor = 0.5 ** (days_since_observation / half_life_days)
    return weight * decay_factor
```

### Calibration Factor
Location: `validation/calibration_engine.py`

```
factor = actual_accuracy / stated_confidence
```

Applied to new predictions: `calibrated = raw_confidence * factor`

### Wilson Score (Conservative Confidence)
Location: `core/pattern_database.py:wilson_score_lower()`

Used for small sample sizes to give conservative lower bounds.

---

## Testing

### Run All Tests
```bash
pytest tests/ -v
```

### Run Without API Calls
```bash
pytest tests/ -v -m "not expensive"
```

### Test Categories
- **JSON parser tests** - No API calls
- **Rate limiter tests** - No API calls
- **Integration tests** - Require `ANTHROPIC_API_KEY`, marked `@pytest.mark.expensive`

### Writing New Tests
```python
import pytest
from datetime import datetime

class TestNewFeature:
    def test_basic_functionality(self):
        # Test without API
        pass

    @pytest.mark.asyncio
    @pytest.mark.expensive  # Marks tests that call APIs
    async def test_with_api(self):
        # Test with real API calls
        pass
```

---

## Common Tasks

### Add a New Pattern Type
1. Add to `PatternType` enum in `core/pattern_extractor.py`
2. Update extraction prompts to include new type
3. Add handling in `_parse_llm_response()`
4. Update documentation

### Add a New LLM Provider
1. Create `llm/providers/{provider}.py`
2. Implement `BaseLLMProvider` interface
3. Add to `UnifiedLLMClient._create_provider()`
4. Add model specs
5. Test thoroughly

### Modify Gate Thresholds
Edit in `unified_system.py:SystemConfig`:
```python
auto_pass_threshold: float = 0.92    # Above this = auto-approved
review_threshold: float = 0.70       # Above this = review required
block_threshold: float = 0.50        # Below this = blocked
```

### Change Decay Half-Life
Edit in `SystemConfig`:
```python
pattern_half_life_days: float = 180.0
```

---

## Database Schema

### events.db
```sql
CREATE TABLE events (
    event_id TEXT PRIMARY KEY,
    who TEXT NOT NULL,           -- JSON array
    what TEXT NOT NULL,
    when_occurred TEXT NOT NULL,
    where_location TEXT,
    why TEXT,
    how TEXT,
    source_id TEXT NOT NULL,
    source_url TEXT,
    raw_text TEXT,
    verification_status TEXT,
    domain TEXT,
    event_type TEXT
);

CREATE TABLE sources (
    source_id TEXT PRIMARY KEY,
    name TEXT,
    source_type TEXT,
    base_reliability REAL,
    notes TEXT
);
```

### patterns.db
```sql
CREATE TABLE patterns (
    pattern_id TEXT PRIMARY KEY,
    pattern_key TEXT NOT NULL,
    subject TEXT NOT NULL,
    pattern_type TEXT NOT NULL,
    description TEXT,
    raw_weight REAL DEFAULT 0.5,
    decayed_weight REAL DEFAULT 0.5,
    supporting_events INTEGER DEFAULT 0,
    total_observations INTEGER DEFAULT 0,
    last_observed TEXT,
    human_override REAL
);
```

### calibration.db
```sql
CREATE TABLE predictions (
    prediction_id TEXT PRIMARY KEY,
    prediction_type TEXT,
    predicted_value TEXT,
    confidence REAL,
    context TEXT,           -- JSON
    was_correct INTEGER,
    outcome_recorded INTEGER DEFAULT 0
);

CREATE TABLE calibration_factors (
    domain TEXT PRIMARY KEY,
    factor REAL DEFAULT 1.0,
    computed_at TEXT,
    sample_size INTEGER
);
```

---

## Environment Variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `ANTHROPIC_API_KEY` | For LLM features | Claude API access |

---

## Gotchas and Pitfalls

### Async/Sync Mixing
The pattern extractor has both sync and async methods. When calling from sync context:
```python
# Use sync wrapper
patterns = extractor.extract_patterns(events)

# Or if you're in async:
patterns = await extractor.extract_patterns_async(events)
```

### Nested Event Loops
If you get `RuntimeError: This event loop is already running`, you're in an async context trying to use `asyncio.run()`. Use `await` instead.

### LLM Graceful Degradation
When `ANTHROPIC_API_KEY` is not set:
- `LLM_AVAILABLE` will be `True` (module imports)
- But client creation will fail
- System falls back to rule-based extraction

### SQLite Locking
SQLite doesn't handle concurrent writes well. For high-volume, consider:
- WAL mode (already enabled)
- Connection pooling
- Migration to PostgreSQL

### Calibration Bootstrap
Calibration factor starts at 1.0. Need ~50+ outcomes before calibration becomes meaningful.

---

## File Reading Order for New Contributors

1. **Start with README.md** - Project overview
2. **Read unified_system.py** - Understand the integration layer
3. **Read core/event_store.py** - Ground truth foundation
4. **Read core/pattern_extractor.py** - Where LLM meets human validation
5. **Read gates/review_gate.py** - Human gate workflow
6. **Read validation/calibration_engine.py** - Learning from outcomes
7. **Read llm/client.py** - LLM integration
8. **Read TRAINING_DATA_REQUIREMENTS.md** - What data is needed

---

## Making Changes

### Before Making Changes
1. Read the relevant module completely
2. Check for related tests in `tests/`
3. Understand the data flow through the system

### Testing Changes
```bash
# Run verification
python verify_system.py

# Run demo
python live_test.py

# Run unit tests
pytest tests/ -v -m "not expensive"
```

### After Making Changes
1. Ensure `verify_system.py` still passes
2. Update docstrings if behavior changed
3. Update UPDATES.md if significant

---

## Architecture Decisions

### Why SQLite?
- Zero configuration
- Good enough for MVP scale
- Easy to inspect/debug
- Portable (single file databases)

### Why Bayesian Updates?
- Handles small sample sizes gracefully
- Prior knowledge can be injected
- Uncertainty decreases with more data
- Mathematically principled

### Why Human Gates?
- Core insight: LLM confidence ≠ actual accuracy
- High-stakes domains need human oversight
- Gates create training data
- Enables calibration learning

### Why Temporal Decay?
- Old patterns may no longer apply
- Encourages fresh data collection
- Prevents stale predictions
- Configurable half-life per domain

---

## Contact and Resources

- **Main Documentation:** README.md
- **Training Guide:** TRAINING_DATA_REQUIREMENTS.md
- **Verification:** VALIDATION_PACKAGE.md
- **LLM Review:** LLM_LAYER_REVIEW.md
- **Project Status:** UPDATES.md
