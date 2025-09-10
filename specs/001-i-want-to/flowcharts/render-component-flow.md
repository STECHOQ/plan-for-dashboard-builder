# Flowchart: Render a Component Instance

This flowchart illustrates the core rendering pipeline, from a state change to a component being updated on the screen.

```mermaid
graph TD
    subgraph State
        A{State Manager broadcasts update}
    end

    subgraph Canvas UI
        B[Canvas logic receives new state]
        C[Loops through each ComponentInstance]
    end

    subgraph Rendering Pipeline
        D[1. Get instance `type` and `properties`]
        E[2. Get blueprint from Component Registry]
        F[3. Run Templating Engine w/ blueprint's HTML & instance's properties]
        G[4. Receive final HTML string]
        H[5. Find `<iframe>` in DOM via instance ID]
        I[6. Set &lt;iframe&gt;.srcdoc to final HTML]
    end

    subgraph Scripting
        J[7. If blueprint has a script, `postMessage` properties to its Web Worker]
    end

    A --> B;
    B --> C;
    C --> D;
    D --> E;
    E --> F;
    F --> G;
    G --> H;
    H --> I;
    I --> J;
```
