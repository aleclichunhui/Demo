# AvePoint Cloud Governance - Object Lifecycle Overview

## 1. Object Lifecycle Flow (Horizontal with vertical subgraph)

```mermaid
flowchart LR
    A[Step 1: Import / Create] --> B{Select Scope}
    B --> C[Team]
    B --> D[Site]
    B --> E[Power Platform]
    B --> F[Exchange Resource]

    C & D & E & F --> G[Step 2: Apply Governance Profiles]

    subgraph G [Step 2: Apply Profiles]
        direction TB
        G1[Renewal]
        G2[External Sharing]
        G3[Contact Election]
        G4[Storage Management]
        G1 --> G2 --> G3 --> G4
    end

    G --> H{Lifecycle Trigger Mode}

    H -- Manual (via Service) --> I[👥 Manual Lifecycle Actions]
    I --> I1[Permission / Membership]
    I1 --> I2[Status / Property]
    I2 --> I3[Storage / Sharing]

    H -- Automatic (via Profile) --> J[🤖 Automated Lifecycle]
    J --> J1[Execute profile-defined rules]
    J1 --> J2[Archive or Delete]
