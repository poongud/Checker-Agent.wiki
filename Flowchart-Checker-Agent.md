
```mermaid
flowchart TD

    %% 1. Initiation (Asynchronous)
    A[Maker Submits Data Status: DRAFT] --> B[API: POST submissions];
    B --> B1[DB: Save Submission Status: PENDING_AI_REVIEW];
    B1 --> C[API: POST submissions-id-run-checker];
    C --> D[Queue: Enqueue LangGraph Job];

    %% 2. LangGraph Orchestrator (Internal Process)
    subgraph LangGraph Orchestrator
        direction TB
        E[pre_validation_node Step 1] --> F[business_rules_node Step 2];
        
        %% Conditional Edge (Router)
        F --> JRT{diff_router};
        JRT --> |old_payload present| G[diff_node Step 3];
        JRT --> |old_payload missing| H;
        G --> H[risk_node Step 4];
        
        H --> I[ai_reasoning_node Step 5];
        I --> J{decision_node - Final Logic};
        
        %% Decision Split
        J --> |APPROVE| J_A[Status: APPROVED];
        J --> |REJECTED| J_R[Status: REJECTED];
        J --> |NEEDS_CHANGES / PENDING_HUMAN_APPROVAL| J_C[Status: NEEDS_CHANGES];

        J_A --> K_V;
        J_R --> K_V;
        J_C --> K_V;
        
        %% New Validation Node
        K_V[post_decision_validation_node] --> K[persist_node - DB Write & Notify];
    end

    D --> E;
    K --> L[DB: Update Final Status & Audit Log];
    L --> M[Notifications Queue Event Fired];
    
    %% 3. Status Retrieval & Loop Closure
    M --> R{Maker / Checker Review Notification};
    R --> |NEEDS_CHANGES| A;
    R --> |APPROVED or REJECTED| END;

    Z[Backend or UI] --> Z1[API: GET review-id];
    Z1 --> Z2[Return final status and latest_review];

    %% Styling
    style A fill:#D4EDDA,stroke:#3C763D,stroke-width:2px;
    style D fill:#D9EDF7,stroke:#31708F,stroke-width:2px;
    style K_V fill:#FFF3CD,stroke:#8A6D3B,stroke-width:2px;
    style K fill:#F9E4A9,stroke:#8A6D3B,stroke-width:2px;
    style R fill:#D4EDDA,stroke:#3C763D,stroke-width:2px;
    style JRT fill:#E5F5FF,stroke:#31708F,stroke-width:2px;
    style J_A fill:#CCFFCC,stroke:#006600,stroke-width:1px;
    style J_R fill:#FFCCCC,stroke:#CC0000,stroke-width:1px;
    style J_C fill:#FFFFCC,stroke:#999900,stroke-width:1px;
    
```