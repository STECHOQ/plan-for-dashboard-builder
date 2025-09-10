# Flowchart: Import New Component Blueprint

This flowchart illustrates the process of a user importing a new custom component into the editor from a `.zip` file.

```mermaid
graph TD
    subgraph User Action
        A[User clicks &quot;Import Blueprint&quot;]
    end

    subgraph File Handling
        B[Show file picker & get file]
        C[Use JSZip to load file in memory]
    end

    subgraph Validation
        D{Is it a valid .zip?}
        E{Manifest & HTML exist?}
        F{Is manifest format correct?}
    end

    subgraph Processing
        G[Read file contents as strings]
        H[Create ComponentBlueprint object]
        I[Save object to IndexedDB]
    end

    subgraph UI Update
        J[Notify Component Registry to refresh]
        K[Re-render Component Library]
        L[Show success toast]
    end

    subgraph Error Handling
        M[Show error toast]
    end

    A --> B;
    B --> C;
    C --> D;
    D -- Yes --> E;
    E -- Yes --> F;
    F -- Yes --> G;
    G --> H;
    H --> I;
    I --> J;
    J --> K;
    K --> L;

    D -- No --> M;
    E -- No --> M;
    F -- No --> M;
```
