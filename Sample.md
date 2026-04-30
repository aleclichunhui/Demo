# AvePoint Cloud Governance – Object Lifecycle (Wide & short layout)

## 1. Object Lifecycle Flow (Horizontal, compact)

```mermaid
flowchart LR
    A["Step 1:<br>Import / Create"] --> B{"Select Scope"}
    B --> C[Team]
    B --> D[Site]
    B --> E[Power Platform]
    B --> F[Exchange Resource]

    C & D & E & F --> G["Step 2:<br>Apply Profiles"]

    subgraph G [Apply Profiles]
        direction TB
        G1[Renewal]
        G2[External Sharing]
        G3[Contact Election]
        G4[Storage Management]
        G1 --> G2 --> G3 --> G4
    end

    G --> H{"Lifecycle<br>Trigger Mode"}

    H -- Manual --> I["Manual Actions<br>• Permission/Membership<br>• Status/Property<br>• Storage/Sharing"]

    H -- Automatic --> J["Auto Lifecycle<br>• Execute profile rules<br>• Archive or Delete"]
