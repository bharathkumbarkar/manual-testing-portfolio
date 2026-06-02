# Requirements Traceability Matrix (RTM)

Maps requirements → test cases → defects, ensuring every requirement is covered and verified.

| Requirement ID | Requirement | Test Case(s) | Status | Linked Defects |
|----------------|-------------|--------------|--------|----------------|
| REQ-AUTH-01 | User can log in with valid credentials | TC-LOGIN-01, TC-LOGIN-11, TC-LOGIN-12 | Pass | — |
| REQ-AUTH-02 | Invalid credentials are rejected securely | TC-LOGIN-02, TC-LOGIN-03, TC-LOGIN-10 | Pass | — |
| REQ-AUTH-03 | Field validation prevents empty submission | TC-LOGIN-04, TC-LOGIN-05 | Pass | — |
| REQ-AUTH-04 | Account locks after repeated failures | TC-LOGIN-06 | Pass | — |
| REQ-AUTH-05 | Sessions persist / invalidate correctly | TC-LOGIN-08, TC-LOGIN-09 | Pass | — |
| REQ-IOT-01 | Devices pair across all supported protocols | TC-IOT-01..04 | Pass | — |
| REQ-IOT-02 | Devices reconnect after hub reboot | TC-IOT-05 | **Fail** | BUG-1042 |
| REQ-IOT-03 | Pairing failures are handled gracefully | TC-IOT-06, TC-IOT-10 | Pass | — |

## Coverage summary
- Requirements covered: **8 / 8 (100%)**
- Pass: 7 · Fail: 1 (tracked as BUG-1042)
