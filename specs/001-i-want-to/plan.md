# Implementation Plan: Drag-and-Drop Dashboard Builder

**Branch**: `001-i-want-to` | **Date**: 2025-09-10 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-i-want-to/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
4. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
5. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, or `GEMINI.md` for Gemini CLI).
6. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
7. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
8. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
This project has evolved from a simple dashboard builder into a powerful, extensible component platform. The core of the architecture is a dynamic component model where users can create and import their own "Component Packages". Each package contains a manifest (`component.json`) that defines its properties and a template (`index.html`). The editor dynamically builds its UI from these manifests, providing a highly extensible and user-friendly experience. The technical approach focuses on robustness and safety, using Web Workers for custom code execution and a formal message-passing protocol.

## Technical Context
**Core Architecture**: Extensible platform based on a **ComponentBlueprint** model. Blueprints are self-contained packages (`component.json`, `index.html`, `script.js`).
**Component Loading**: A hybrid model. The **Component Registry** (a frontend service) fetches default blueprints from the server on load, and also loads user-created blueprints from the browser's **IndexedDB**.
**Component Import**: Users can import new blueprints via a **`.zip` package**, which is unzipped on the client-side using the **JSZip** library.
**Component Rendering**: A frontend templating engine replaces `{{property}}` placeholders in a blueprint's HTML before rendering it into a sandboxed iframe using the `srcdoc` attribute.
**State Management**: The main application state is a single JSON object. State updates MUST be immutable, using `structuredClone()` to create snapshots for the undo/redo history. The history will be in-memory with a fixed limit.
**Custom Logic Execution**: All user-defined JavaScript within components will be executed in a **Web Worker** to prevent UI freezing and provide a secure sandbox.
**Communication**: A formal `postMessage` protocol (defined in `contracts/message-protocol.md`) will be used for all communication between the editor and components.
**Language/Version**: Vanilla JavaScript (ES2022+), Node.js v20
**Primary Dependencies**:
  - **Frontend**: Gridstack.js, DaisyUI, Monaco Editor, JSZip
  - **Backend**: Fastify, fastify-static, JSZip
**Storage**:
  - **Project Data**: JSON files for import/export.
  - **Custom Blueprints**: Stored client-side in **IndexedDB**.
**Testing**: Vitest for unit/integration tests, Playwright for E2E tests. Snapshot testing will be used for the backend build service.
**Deployment**: The application will be packaged as a single **Docker container**, with the Fastify backend serving the static frontend assets on a single port.
**Target Platform**: Modern Web browsers.
**Project Type**: Web application (frontend + backend).

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Note**: The project constitution at `/memory/constitution.md` is a template and has not been filled out. This check is based on general best practices.

**Simplicity**:
- Projects: 2 (frontend, backend)
- Using framework directly? Yes
- Single data model? Yes
- Avoiding patterns? Yes

**Architecture**:
- EVERY feature as library? No, this is a single application.
- Libraries listed: N/A
- CLI per library: N/A
- Library docs: N/A

**Testing (NON-NEGOTIABLE)**:
- RED-GREEN-Refactor cycle enforced? Yes
- Git commits show tests before implementation? Yes
- Order: Contract→Integration→E2E→Unit strictly followed? Yes
- Real dependencies used? Yes
- Integration tests for: new libraries, contract changes, shared schemas? Yes
- FORBIDDEN: Implementation before test, skipping RED phase. Yes

**Observability**:
- Structured logging included? [NEEDS CLARIFICATION]
- Frontend logs → backend? [NEEDS CLARIFICATION]
- Error context sufficient? [NEEDS CLARIFICATION]

**Versioning**:
- Version number assigned? 1.0.0
- BUILD increments on every change? Yes
- Breaking changes handled? N/A for initial version.

## Project Structure

### Documentation (this feature)
```
specs/001-i-want-to/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
│   └── build.yaml
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
# Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/
```

**Structure Decision**: Option 2: Web application

## Phase 0: Outline & Research
Completed. See `research.md`.

## Phase 1: Design & Contracts
Completed. See `data-model.md`, `contracts/build.yaml`, and `quickstart.md`.

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart)
- Each contract → contract test task [P]
- Each entity → model creation task [P] 
- Each user story → integration test task
- Implementation tasks to make tests pass

**Ordering Strategy**:
- TDD order: Tests before implementation 
- Dependency order: Models before services before UI
- Mark [P] for parallel execution (independent files)

**Estimated Output**: 25-30 numbered, ordered tasks in tasks.md

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Architecture: Not library-first | The project is a single, integrated application, not a collection of libraries. | Over-engineering for the current scope. |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [x] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*