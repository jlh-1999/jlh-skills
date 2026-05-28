---
name: testing-example-creator
description: Generate comprehensive test cases (unit, integration, E2E) by analyzing code functionality, component structure, and input/output logic. Use PROACTIVELY when the user asks to create tests, generate test cases, write test examples, or build test suites for their project. Also use when the user mentions test coverage, test gaps, or wants to verify their code works correctly.
---

# Testing Example Creator

Analyzes a project's source code to understand its functionality, components, data flow, and I/O contracts, then generates comprehensive test cases that maximize coverage of the project's features.

## When to Use

- User asks to "generate test cases" or "create tests" for a project
- User wants to improve test coverage or identify test gaps
- User needs E2E tests that cover the full processing pipeline
- User wants unit tests for individual functions/classes
- User asks to "verify the code works" or "test all features"

## Workflow

### Phase 1: Codebase Analysis

Read the project's source files to build a complete understanding. Do NOT skip any source file -- every module may contain testable logic.

**1.1 Map the module structure**

List all source files and identify:
- Public classes and their methods
- Standalone functions and their signatures
- Module-level constants and configuration
- Import dependencies between modules

**1.2 Extract I/O contracts**

For each function/method, identify:
- Input parameters (types, required vs optional, valid ranges)
- Return values (type, structure, possible states)
- Side effects (state mutation, I/O, logging)
- Exceptions raised and error conditions

**1.3 Trace data flow**

Follow one complete request/input through the system:
- Where does data enter?
- How is it transformed at each stage?
- What are the intermediate representations?
- Where does it exit?

**1.4 Identify state machines**

Find components with lifecycle states:
- What states exist?
- What triggers transitions?
- What behavior differs per state?
- What are the invalid/error states?

### Phase 2: Test Case Generation

**2.1 Unit tests -- one per function/method**

For each function, generate test cases covering:

| Category | What to test |
|----------|-------------|
| Happy path | Normal input produces expected output |
| Empty/null | None, empty list, empty string, zero |
| Boundary | Min/max values, edge of valid range |
| Invalid input | Wrong type, out of range, malformed |
| Error path | Conditions that trigger exceptions |

**2.2 Integration tests -- module interactions**

Test how modules work together:
- Real object A calls real object B (no mocks)
- State accumulation across multiple calls
- Correct propagation of return values and exceptions

**2.3 E2E tests -- full pipeline**

Test the complete processing flow:
- Construct realistic input data matching the project's JSON schema
- Send input through the main entry point
- Verify output structure, status fields, and data integrity
- Test multi-step scenarios (e.g., normal then missing then recovery then offline)

**2.4 State machine tests**

For components with lifecycle states:
- Verify initial state
- Test each valid transition
- Test that invalid transitions are blocked or handled
- Test re-entry (e.g., going offline then coming back)

### Phase 3: Write Tests Following Project Conventions

Before writing, read at least one existing test file to capture the project's conventions:

- **File header**: `# -*- coding: utf-8 -*-` with module docstring
- **Imports**: `from __future__ import annotations` first, then stdlib, then third-party, then project modules
- **Naming**: `TestClassName` with `test_method_name` methods
- **Fixtures**: `@pytest.fixture` for reusable test objects
- **Helpers**: `_make_*()` functions for constructing test data
- **Assertions**: Plain `assert` statements, not `self.assert*`
- **Markers**: Use `@pytest.mark.unit`, `@pytest.mark.integration`, `@pytest.mark.e2e` when the project uses them
- **Docstrings**: Brief description of what each test verifies

### Phase 4: Output Format

Generate test cases in this structure:

```python
# -*- coding: utf-8 -*-
"""
tests/test_<module_name>.py
Module being tested: src/<module_name>.py
"""
from __future__ import annotations

import pytest
from src.<module_name> import <ClassOrFunction>


# ================================================================
#  Fixtures
# ================================================================

@pytest.fixture
def <fixture_name>() -> <Type>:
    """Brief description."""
    return <construction>


# ================================================================
#  Unit Tests: <ClassName or FunctionName>
# ================================================================

class Test<ClassName>:
    """Tests for <ClassName>."""

    def test_<scenario_description>(self, <fixtures>):
        """What this test verifies in one sentence."""
        # Arrange
        ...
        # Act
        result = ...
        # Assert
        assert result == expected


# ================================================================
#  Integration Tests
# ================================================================

class Test<ModuleA>With<ModuleB>:
    """Integration tests for <ModuleA> + <ModuleB>."""
    ...


# ================================================================
#  E2E Tests
# ================================================================

class Test<Feature>E2E:
    """End-to-end tests for <feature>."""
    ...
```

## After Writing Tests

1. Run the tests: `python -m pytest tests/test_<new_file>.py -v`
2. If any test fails, fix the test (not the production code) unless the test reveals a real bug
3. Report: total tests written, passed, failed, and what each test class covers

## Coverage Checklist

Ensure generated tests cover ALL of the following where applicable:

- [ ] Every public function/method -- at least happy path
- [ ] Every exception type that can be raised
- [ ] Empty/null inputs for every collection parameter
- [ ] Boundary values for every numeric parameter
- [ ] State machine: every state + every valid transition
- [ ] Multi-step scenarios (accumulated state across calls)
- [ ] Concurrent/thread-safety if the code uses locks
- [ ] Fallback/graceful degradation paths
- [ ] Output format correctness (all required fields present, correct types)
- [ ] Immutability: verify original inputs are not mutated
