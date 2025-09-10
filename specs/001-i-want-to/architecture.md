# Application Architecture

This document provides a high-level overview of the Dashboard Builder's system architecture.

## Core Philosophy

The application is designed as an **extensible platform**. The core goal is to provide a robust editor while allowing users to create and import their own custom components. This is achieved through a decoupled architecture that separates the editor's core logic from the components it manages.

## High-Level Structure

The system is a **Single-Page Application (SPA)** with a minimal backend.

```mermaid
graph TD
    subgraph "Browser (Client-Side)"
        FrontendApp["Frontend Application (Editor UI)"]
        BrowserDB["Browser Storage (IndexedDB for Custom Blueprints)"]
    end

    subgraph "Server (Backend)"
        WebServer["Web Server (Fastify)"]
        BuildAPI["POST /api/build"]
        BuildService["Build Service"]
    end

    User("User") --> FrontendApp
    FrontendApp -- "Fetches default blueprints from" --> WebServer
    FrontendApp -- "Loads/Saves custom blueprints to" --> BrowserDB
    FrontendApp -- "Sends project JSON to" --> BuildAPI
    BuildAPI --> BuildService
    BuildService -- "Returns .zip file to" --> User
```

### Frontend (The Editor)
The entire interactive editor runs in the user's browser. It is responsible for all rendering, state management, and user interaction. It is composed of several key services (plain JavaScript objects/classes):

- **State Manager**: Holds the entire project state in memory and manages the undo/redo history.
- **Component Registry**: Manages the list of available `ComponentBlueprint`s by fetching defaults from the server and loading custom ones from IndexedDB.
- **Rendering Engine**: Subscribes to the State Manager and updates the DOM when the state changes. It uses a templating engine to convert `ComponentInstance` data into final HTML for the iframes.
- **Communication Service**: Manages `postMessage` communication between the editor and component iframes/workers.

### Backend (The Build Utility)
The backend has a single responsibility: to take a finished project's JSON data and compile it into a deployable, static website. It does not participate in the real-time editing process.

## Technical Context

- **Core Architecture**: Extensible platform based on a **ComponentBlueprint** model.
- **Component Loading**: A hybrid model. The **Component Registry** fetches default blueprints from the server and loads user-created blueprints from the browser's **IndexedDB**.
- **Component Import**: Users import new blueprints via a **`.zip` package**, unzipped on the client-side using the **JSZip** library.
- **Component Rendering**: A templating engine replaces `{{property}}` placeholders in a blueprint's HTML before rendering it into a sandboxed iframe using the `srcdoc` attribute.
- **State Management**: State updates are immutable, using `structuredClone()` for undo/redo snapshots. History is in-memory with a fixed limit.
- **Custom Logic Execution**: User scripts run in a **Web Worker** for safety.
- **Language**: Vanilla JavaScript (ES2022+), Node.js v20
- **Dependencies**:
  - **Frontend**: Gridstack.js, DaisyUI, Monaco Editor, JSZip
  - **Backend**: Fastify, JSZip
- **Storage**:
  - **Project Data**: JSON files.
  - **Custom Blueprints**: Client-side in **IndexedDB**.
- **Deployment**: Single **Docker container**.
