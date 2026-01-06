```mermaid
graph TD
    %% Entry Point 1: Specific Content
    subgraph UI_Web [Web App Interface]
        A[Content Item] --> B["Info Label<br/>(Web, CSV, Datalab)"]
    end

    %% Entry Point 2: Centralized List
    subgraph UI_Catalog [Special Memberships Page]
        C[List of Available Memberships]
        C --> C1[Browse Membership Tiers]
    end

    B -->|Click| Modal

    subgraph Modal [Popup Info Dialog Modal]
        direction TB
        M_Start[Current Access Description] --> Branch{Check Availability}
        
        subgraph State_A [Scenario: No Higher Access]
            Branch -->|Max Access| A1[Display Status Only]
        end

        subgraph State_B [Scenario: Higher Access Available]
            Branch -->|Upgrade Possible| B1[List Other Access Scopes]
            B1 --> B2[Request Access Button]
        end
    end

    %% Both paths lead to the Form
    B2 -->|Click| RequestForm
    C1 -->|Click 'Request'| RequestForm

    subgraph RequestForm [Access Request Form]
        F1[Special Membership Metadata<br/>Data Provider Info] --> F2[/Input: Reason for Request/]
        F2 --> F3[Submit Request]
    end

    %% Visual Styling
    style UI_Web fill:#f5f5f5,stroke:#333
    style UI_Catalog fill:#f5f5f5,stroke:#333
    style Modal fill:#f0f7ff,stroke:#0052cc
    style State_A fill:#ffffff,stroke:#999,stroke-dasharray: 5 5
    style State_B fill:#ffffff,stroke:#00875a
    style RequestForm fill:#fff7ed,stroke:#c2410c
```


```mermaid
graph LR
    %% Data Source
    DB[(Database:<br/>Pending Request)] --> Portal

    subgraph Portal [Partner Admin Portal]
        direction LR
        P1[Request List] --> P2{Cross-Inst.<br/>Check}
        
        %% Automated Branch
        P2 -->|Found| P3{Auto-Grant<br/>Enabled?}
        P3 -->|Yes| Auto[Mark: Already Checked]
        
        %% Manual Branch
        P2 -->|Not Found| Manual[Manual Review]
        P3 -->|No| Manual
        
        Manual --> P4[Review Reason]
        P4 --> P5{Decision}
    end

    %% Rejection Path
    P5 -->|No| Denied[Confirm Reject]
    Denied --> Email_Fail[Access Denied Email]

    %% Approval Path (Merges Auto and Manual)
    Auto --> Fulfillment
    P5 -->|Yes| Confirm[Confirm Dialog]
    Confirm --> Fulfillment

    subgraph Fulfillment [Access Fulfillment]
        direction TB
        F1[Award Membership]
        F1 --> F2[Grant permissions:<br/>Web, CSV, Datalab]
        F2 --> F3[Success Email]
    end

    %% Styling
    style Portal fill:#eff6ff,stroke:#1e40af
    style Fulfillment fill:#faf5ff,stroke:#6b21a8
    style Auto fill:#dcfce7,stroke:#166534
    style Manual fill:#fff7ed,stroke:#c2410c
    style Email_Fail fill:#fee2e2,stroke:#b91c1c
```