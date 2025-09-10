# Flowchart: State Update & Undo/Redo

This flowchart describes the logic within the State Manager for handling state changes and the undo/redo functionality.

```mermaid
graph TD
    subgraph "New State Update"
        A[UI action triggers update with new state] --> B[State Manager receives new state];
        B --> C[1. Push clone of CURRENT state to undoStack];
        C --> D{undoStack full?};
        D -- Yes --> E[Remove oldest entry];
        D -- No --> F;
        E --> F[2. Clear redoStack];
        F --> G[3. Set new state as CURRENT state];
        G --> H[4. Broadcast update to all subscribers];
    end

    subgraph "Undo Action"
        I[User clicks Undo] --> J{undoStack empty?};
        J -- No --> K[1. Pop 'previousState' from undoStack];
        K --> L[2. Push clone of CURRENT state to redoStack];
        L --> M[3. Set 'previousState' as CURRENT state];
        M --> H;
        J -- Yes --> N[Do nothing];
    end

    subgraph "Redo Action"
        O[User clicks Redo] --> P{redoStack empty?};
        P -- No --> Q[1. Pop 'futureState' from redoStack];
        Q --> R[2. Push clone of CURRENT state to undoStack];
        R --> S[3. Set 'futureState' as CURRENT state];
        S --> H;
        P -- Yes --> T[Do nothing];
    end
```
