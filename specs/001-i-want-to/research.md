# Research for Drag-and-Drop Dashboard Builder

## Testing Framework

*   **Decision**: Use Vitest for unit and integration testing, and Playwright for end-to-end testing.
*   **Rationale**: 
    *   Vitest is a modern test runner that is fast and compatible with Vite, which is already part of the tech stack.
    *   Playwright provides reliable end-to-end testing across different browsers and can handle complex scenarios like interacting with iframes.
*   **Alternatives considered**: Jest, Cypress. Jest is a solid choice but Vitest is more aligned with the Vite ecosystem. Cypress is also a great E2E tool, but Playwright has better support for multi-tab scenarios and has a slightly more modern architecture.

## Performance Goals

*   **Decision**: Target standard web performance metrics.
    *   Largest Contentful Paint (LCP) < 2.5s
    *   First Input Delay (FID) < 100ms
    *   Cumulative Layout Shift (CLS) < 0.1
*   **Rationale**: These are the standard Core Web Vitals recommended by Google and are a good starting point for ensuring a good user experience.

## Scale/Scope

*   **Decision**: The initial version will be designed for single users and small to medium-sized projects (up to 20 pages and 200 components).
*   **Rationale**: This is a new product, so it's better to start with a focused scope and iterate. The architecture should be flexible enough to scale in the future.

## Dynamic Components (Dialogs/Toasts) with iframes

*   **Decision**: Use `postMessage` to communicate from the component iframe to the parent window. The parent window will be responsible for displaying dialogs and toasts.
*   **Rationale**: This is a standard and secure way for iframes to communicate with the parent. The parent window can have a dedicated area for notifications and dialogs, which will be displayed on top of the editor UI.
*   **Alternatives considered**: None, as this is the most viable and secure approach with iframes.
