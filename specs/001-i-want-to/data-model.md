# Data Model for Dashboard Builder

This document describes the data structures used in the project. All property names use camelCase.

## Primary Data Structures

### 1. ComponentBlueprint
This represents the definition of a component type. Blueprints are loaded into the Component Registry. Default blueprints are loaded from the server, while user-created blueprints are loaded from the browser's IndexedDB.

*   `type`: (string) A unique identifier for the blueprint (e.g., "my-org/special-button").
*   `name`: (string) A human-readable name for the component (e.g., "Special Button").
*   `properties`: (Array<object>) An array defining the editable properties for the component's manifest.
*   `htmlTemplate`: (string) The raw HTML string for the component, including `{{placeholders}}`.
*   `scriptContent`: (string, optional) The JavaScript content associated with the component.

### 2. ComponentInstance
This represents a specific instance of a component placed on the canvas. This is what is stored in the main project JSON.

*   `id`: (string) A unique identifier for this component instance.
*   `type`: (string) The type of the component, which MUST correspond to the `type` of an installed `ComponentBlueprint`.
*   `x`, `y`, `w`, `h`: (number) The Gridstack layout properties.
*   `locked`: (boolean, optional) If true, the component cannot be moved or resized.
*   `properties`: (object) A key-value map of the current property values for this instance (e.g., `{ "label": "Hello World" }`).

### 3. Project
The root object of the project's JSON file.

*   `pages`: (Array<Page>) A list of pages in the project.
*   `theme`: (Theme) The theme configuration for the project.

### 4. Page
*   `name`: (string) The name of the page.
*   `isDefault`: (boolean) If true, this is the root page.
*   `components`: (Array<ComponentInstance>) A list of component instances on the page.

### 5. Theme
*   `baseTheme`: (string, optional) The name of the base DaisyUI theme.
*   `customStyles`: (object, optional) Specific style overrides.