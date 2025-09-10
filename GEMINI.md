# Gemini Assistant Context

## Project: Drag-and-Drop Dashboard Builder

### Tech Stack
-   **Frontend**: Vite, DaisyUI, Gridstack.js, Monaco Editor
-   **Backend**: Node.js, Fastify (for the build service)
-   **Testing**: Vitest, Playwright

### Architecture
-   Components are isolated in iframes.
-   Communication between iframes and the main application is done via `postMessage`.
-   The editor has a frontend and a backend. The backend is a build service.
-   The entire editor will be packaged in a Docker container.

### Data Model
-   Projects are imported/exported as JSON.
-   The root of the JSON is a `Project` object containing `pages` and a `theme`.
-   `Page` objects contain `components`.
-   `Component` objects have `id`, `type`, `content`, `grid_position`, and `children` (for nested grids).
