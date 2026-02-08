<!-- SYNC IMPACT REPORT
Version change: N/A (initial creation) → 1.0.0
List of modified principles: N/A (initial creation)
Added sections: All principles and sections (initial constitution creation)
Removed sections: None
Templates requiring updates:
  - ✅ .specify/templates/plan-template.md (to reference new principles)
  - ✅ .specify/templates/spec-template.md (to reference new principles)
  - ✅ .specify/templates/tasks-template.md (to reference new principles)
  - ⚠ .specify/templates/commands/*.md (verify no outdated references)
  - ⚠ README.md (update references to principles if applicable)
Follow-up TODOs: None
-->

# CLI Todo App Constitution

## Core Principles

### Spec-Driven Development Only
Spec-driven development is mandatory: Specifications must be written and approved before any implementation begins. All changes require updated specs before implementation starts. This ensures clear requirements, testable outcomes, and prevents scope creep.

### No Manual Coding
No manual coding without following the spec-driven approach. All code must be generated based on specifications and tasks. Manual implementation bypasses the spec-driven process and violates our development principles. All changes must follow the spec → plan → tasks → implementation workflow.

### Clean Architecture & SRP
Clean architecture principles must be followed with strict Single Responsibility Principle (SRP) adherence. Each component must have a single, well-defined responsibility. Separate concerns between business logic, CLI interface, and data management. Maintain clear dependency boundaries and avoid tight coupling between modules.

### Deterministic, Testable Behavior
All functionality must exhibit deterministic, testable behavior. Every feature must be unit tested with clear, reproducible test cases. Functions must have predictable outputs for given inputs. Error handling must be consistent and testable. All CLI commands must be testable in isolation.

### Python 3.13+ & UV Package Manager
The project must use Python 3.13 or higher as the minimum supported version. UV must be used as the package manager for all dependency management. All code must be compatible with the specified Python version. Dependencies must be managed through pyproject.toml and UV for consistency.

### CLI Interface Only, No Persistence
The application must provide a command-line interface only with no persistent storage. All data exists only in memory during the application runtime. No file-based storage, databases, or external persistence mechanisms are allowed. The application state is reset upon termination. CLI commands must follow standard conventions and provide clear, text-based output.

## Additional Constraints

The application must follow CLI best practices with clear command structure and help documentation. Error messages must be user-friendly and provide actionable guidance. Input validation must be robust to prevent application crashes. Performance should be optimized for typical todo list operations (add, list, complete, delete) with minimal latency. Memory usage should remain efficient even with larger todo lists.

## Development Workflow

All development must follow the spec-driven approach: spec → plan → tasks → implementation. Code reviews must verify compliance with all constitution principles. Automated tests must pass before merging. Changes must be small, focused, and testable. Each pull request must reference the corresponding spec and task items. Breaking changes require explicit approval and justification.

## Governance

This constitution supersedes all other development practices and guidelines. All team members must comply with these principles. Amendments require formal documentation, team approval, and a migration plan if applicable. Code reviews must verify constitution compliance. Deviations require explicit exception approval with documented justification. The constitution is versioned separately from the application code.

**Version**: 1.0.0 | **Ratified**: 2025-01-01 | **Last Amended**: 2025-12-31
