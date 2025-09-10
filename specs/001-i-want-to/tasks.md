# Tasks: Extensible Dashboard Builder

**Input**: Design documents from `/specs/001-i-want-to/`
**Prerequisites**: plan.md, research.md, data-model.md, contracts/

This task list is generated based on the architectural plan for a **Vanilla JavaScript** frontend. It follows a Test-Driven Development (TDD) workflow.

## Phase 1: Project Setup
- [ ] **T001**: Initialize a monorepo using `pnpm workspace` to manage the frontend and backend projects.
- [ ] **T002**: Set up the `backend` project using Fastify (plain JavaScript).
- [ ] **T003**: Set up the `frontend` project using Vite with a **vanilla JS** template.
- [ ] **T004** [P]: Install necessary backend dependencies (`fastify`, `fastify-static`, `jszip`).
- [ ] **T005** [P]: Install necessary frontend dependencies (`gridstack`, `daisyui`, `monaco-editor`, `jszip`).
- [ ] **T006** [P]: Configure ESLint and Prettier for the entire monorepo.
- [ ] **T007**: Create a root `Dockerfile` to build and serve the application as a single container.

## Phase 2: Backend (Build Service) - TDD
**CRITICAL: Tests in this phase MUST be written and fail before implementation.**
- [ ] **T008** [P]: Write a failing contract test for the `POST /api/build` endpoint using Vitest.
- [ ] **T009** [P]: Create snapshot tests for the build service with several scenarios (e.g., empty, basic, and multi-page projects).
- [ ] **T010**: Implement the backend build service and the `/api/build` endpoint to make the tests pass.

## Phase 3: Frontend (Core Editor) - TDD
- [ ] **T011**: Design and implement a global state manager in vanilla JS. It should hold the project state (which contains `ComponentInstance` data, not blueprints) and handle undo/redo using `structuredClone`.
- [ ] **T012**: Implement a core rendering service responsible for all DOM manipulation and `srcdoc` updates.
- [ ] **T013**: Implement the main application layout (e.g., creating the divs for the sidebar, canvas, and properties panel) using the rendering service.
- [ ] **T014** [P]: Write a failing integration test (using Playwright) for adding a component to the canvas.
- [ ] **T015**: Implement the Component Registry service. It must fetch default blueprints from the server and load custom blueprints from IndexedDB, merging them into a single list.
- [ ] **T016**: Implement the Component Library UI. It should read from the registry and render the list of available components in the sidebar.
- [ ] **T017**: Implement the Gridstack-based canvas, writing the logic to add/remove/update grid items based on changes in the application state. This should make the test from T014 pass.
- [ ] **T018** [P]: Write a failing integration test for the undo/redo functionality.
- [ ] **T019**: Implement the undo/redo logic in the state manager to make the test from T018 pass.
- [ ] **T020** [P]: Write a failing integration test for the dynamic properties panel.
- [ ] **T021**: Implement the dynamic properties panel. It should subscribe to state changes and, when a component is selected, dynamically build an HTML form for that component's properties based on its manifest. This should make the test from T020 pass.

## Phase 4: Frontend (Advanced Features) - TDD
- [ ] **T022**: Implement the templating engine that replaces `{{property}}` placeholders in component HTML.
- [ ] **T023**: Implement the Web Worker environment for sandboxing custom component scripts.
- [ ] **T024**: Implement the `postMessage` communication bus for editor/component interaction.
- [ ] **T025**: Implement the custom component import feature, using JSZip to handle `.zip` packages and save the extracted blueprint to IndexedDB.
- [ ] **T026**: Integrate the Monaco Editor for editing the HTML/script content of blueprints.
- [ ] **T027**: Implement the project import/export feature.

## Phase 5: Polish
- [ ] **T028** [P]: Write unit tests for critical services like the state manager, templating engine, and component registry.
- [ ] **T029** [P]: Create comprehensive documentation for developers on how to create and structure a `ComponentBlueprint` package.
- [ ] **T030** [P]: Review and refine the overall application UI/UX, ensuring DaisyUI styles are applied correctly.