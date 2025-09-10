# Flowchart: Backend Project Build

This flowchart describes the server-side process that occurs when a user requests to build their project.

```mermaid
graph TD
    A[Frontend sends POST /api/build with project JSON] --> B{Backend receives request};
    B --> C{Validate Project JSON};
    C -- Valid --> D[Call Build Service];
    C -- Invalid --> E[Return 400 Bad Request];

    subgraph Build Service
        F[1. Create temporary build directory]
        G[2. Copy base Vite template to temp dir]
        H[3. Generate source files from project JSON &#40;HTML pages, JS router, etc.&#41;]
        I[4. Run `vite build` on temp dir]
        J{Build successful?}
        K[5. Zip the resulting 'dist' directory]
        L[6. Clean up temporary directory]
    end

    D --> F;
    F --> G;
    G --> H;
    H --> I;
    I --> J;
    J -- Yes --> K;
    K --> L;
    
    J -- No --> M[Clean up temp dir & throw error];
    M --> N[Return 500 Internal Server Error];
    
    L --> O[Return .zip file with 200 OK];
```
