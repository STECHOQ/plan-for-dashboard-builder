# Glossary

This document defines the key conceptual and technical terms used in the Dashboard Builder project.

## Conceptual Entities

These are the high-level concepts from the user's perspective.

- **Project**: Represents the entire dashboard application, including all pages, components, and settings.
- **Page**: A wrapper for components. The page's name automatically generates its path (e.g., a page named `Test` is accessible at `/test`). One page must be set as the `Default Page` to handle the root path.
- **Component**: A visual element on a page. (Note: This is the general term. For technical details, see `ComponentBlueprint` and `ComponentInstance`).
- **Component Group**: A reusable component that acts as a nested grid, allowing other components to be placed inside it.
- **Theme**: Defines the visual style of the project (e.g., colors, fonts).

## Architectural Terms

These are the key technical components of the application's architecture.

- **Component Blueprint**: The definition or "blueprint" of a component type. It is a package of files (a `component.json` manifest, an `index.html` template, and an optional `script.js`) that defines a component's properties and appearance.
- **Component Instance**: An actual component that has been placed on the canvas. It contains a reference (`type`) to its blueprint, along with its specific position (`x`, `y`, `w`, `h`) and property values.
- **Component Registry**: A frontend service that loads all available `ComponentBlueprint`s (both default ones from the server and custom ones from the browser's IndexedDB).
- **Manifest (`component.json`)**: The JSON file within a blueprint that defines its name, `type`, and the editable properties that will appear in the UI.
- **State Manager**: The global JavaScript object in the frontend that holds the entire project state in memory and manages the undo/redo history.
- **Rendering Engine**: The frontend service responsible for taking a `ComponentInstance` and its blueprint and rendering the final HTML into an iframe on the canvas.
- **Templating Engine**: The specific part of the Rendering Engine that replaces `{{placeholders}}` in a blueprint's HTML with the property values from a `ComponentInstance`.
