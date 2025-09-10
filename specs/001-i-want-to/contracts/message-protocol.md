# Message Protocol

This document defines the `postMessage` communication protocol between the editor's main window and the components running in iframes/workers.

## Message Structure

All messages MUST adhere to the following structure:

```json
{
  "type": "MESSAGE_TYPE_IN_SCREAMING_SNAKE_CASE",
  "payload": { ... }
}
```

- `type`: A string that uniquely identifies the action to be taken.
- `payload`: An object containing the data necessary for the action.

---

## Editor-Bound Messages (Component → Editor)

Messages sent from a component to the main editor window.

### `SHOW_DIALOG`

Requests the editor to display a modal dialog.

- **Type**: `SHOW_DIALOG`
- **Payload**:
  - `title`: (string) The title of the dialog.
  - `content`: (string) The HTML content to display inside the dialog.

### `SHOW_TOAST`

Requests the editor to display a temporary toast notification.

- **Type**: `SHOW_TOAST`
- **Payload**:
  - `message`: (string) The text to display in the toast.
  - `variant`: (string, optional) The type of toast (e.g., `info`, `success`, `warning`, `error`). Defaults to `info`.

### `NAVIGATE_INTERNAL`

Requests the editor to navigate to another page within the project.

- **Type**: `NAVIGATE_INTERNAL`
- **Payload**:
  - `pageName`: (string) The name of the page to navigate to. The editor MUST verify this is a valid page before navigating.

---

## Component-Bound Messages (Editor → Component)

Messages sent from the main editor to a component.

### `STATE_UPDATE`

Informs a component that its internal state or properties have been updated by the editor.

- **Type**: `STATE_UPDATE`
- **Payload**: The new state object for the component.

