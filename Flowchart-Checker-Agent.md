```mermaid
flowchart TD

    %% 1. Initiation (Asynchronous)
    A[Maker Submits Data Status: DRAFT] --> B[API: POST submissions];
    B --> B1[DB: Save Submission Status: PENDING_AI_REVIEW];
    B1 --> C[API: POST submissions-id-run-checker];
    C --> D[Queue: Enqueue LangGraph Job];

    %% 2. LangGraph Execution (Internal Process)
    subgraph LangGraph Orchestrator Async
        direction TB``
        E[pre_validation_node Step 1] --> F[business_rules_node Step 2];
        F --> G[diff_node Step 3];
        G --> H[risk_node Step 4];
        H --> I[ai_reasoning_node Step 5];
        I --> J{decision_node Determine Final Status};
        J --> K[persist_node DB Write & Notify];
    end

    D --> E;
    K --> L[DB: Update Submission Status Audit Log Write];
    L --> M[Notifications Queue Event Fired];
    
    %% 3. Status Retrieval & Loop for NEEDS_CHANGES
    Z[Backend or UI] --> Z1[API: GET review-id];
    Z1 --> Z2[Return final status and latest_review];

    M --> R{Maker Reviews Notification};
    R --> |NEEDS_CHANGES| A;
    R --> |APPROVED or REJECTED| END;


    %% Styling
    style A fill:#D4EDDA,stroke:#3C763D,stroke-width:2px;
    style D fill:#D9EDF7,stroke:#31708F,stroke-width:2px;
    style K fill:#F9E4A9,stroke:#8A6D3B,stroke-width:2px;
    style Z1 fill:#EBEBEB,stroke:#999999,stroke-width:1px;
    style R fill:#D4EDDA,stroke:#3C763D,stroke-width:2px;
```