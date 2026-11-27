# As-Is Swimlane: Credit Card Application (India)

S = from public sources, A = assumed. Internal steps are assumptions.

| # | Lane | Step | Basis |
|---|---|---|---|
| 1 | Applicant | Starts the application | S |
| 2 | Digital app | Validates details, sends mobile OTP | A |
| 3 | Applicant | Provides PAN and Aadhaar OTP | S |
| 4 | KYC team | Video KYC with an agent | S |
| 5 | Credit risk | Bureau and income checks | A |
| 6 | Credit risk | Decision: approve, decline or refer | A |
| 7 | Digital app | Status update by SMS or app | A |
| 8 | Applicant | Offer shown, explicit consent given | S |
| 9 | Operations | Card produced and dispatched | A |
| 10 | Applicant | Receives card, sets PIN | S |
| 11 | Applicant | Activates card; OTP consent sought if inactive after 30 days | S |
| 12 | Customer care | Helps with stuck applications | A |

```mermaid
flowchart LR
  subgraph Applicant
    A1[1 Start application] --> A3[3 PAN and Aadhaar OTP]
    A8[8 Offer and explicit consent] --> A10[10 Receive card, set PIN] --> A11[11 Activate]
  end
  subgraph DigitalApp[Digital app]
    D2[2 Validate, mobile OTP]
    D7[7 Status update]
  end
  subgraph KYC[KYC team]
    K4[4 Video KYC]
  end
  subgraph Risk[Credit risk]
    R5[5 Bureau and income checks] --> R6[6 Decision]
  end
  subgraph Ops[Operations]
    O9[9 Produce and dispatch card]
  end
  subgraph Care[Customer care]
    C12[12 Help stuck applications]
  end
  A1 --> D2 --> A3 --> K4 --> R5
  R6 --> D7 --> A8 --> O9 --> A10
  A11 -.-> C12
```
