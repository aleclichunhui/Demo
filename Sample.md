# AvePoint Cloud Governance – Object Lifecycle (Screen‑friendly layout)

## 1. Object Lifecycle Flow (Vertical / compact)

```mermaid
flowchart TD
    A["Step 1:<br>Import / Create"] --> B{"Select Scope"}
    B --> C["Team"]
    B --> D["Site"]
    B --> E["Power Platform"]
    B --> F["Exchange Resource"]

    C & D & E & F --> G["Step 2:<br>Apply Governance Profiles"]

    subgraph G [Step 2: Apply Profiles]
        direction TB
        G1["Renewal"]
        G2["External Sharing"]
        G3["Contact Election"]
        G4["Storage Management"]
        G1 --> G2 --> G3 --> G4
    end

    G --> H{"Lifecycle<br>Trigger Mode"}

    H --"Manual<br>(via Service)"--> I["👥 Manual Actions"]
    I --> I1["Permission /<br>Membership"]
    I1 --> I2["Status /<br>Property"]
    I2 --> I3["Storage /<br>Sharing"]

    H --"Automatic<br>(via Profile)"--> J["🤖 Automated Lifecycle"]
    J --> J1["Execute<br>profile rules"]
    J1 --> J2["Archive<br>or Delete"]
