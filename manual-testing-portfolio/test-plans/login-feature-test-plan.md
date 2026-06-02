# Test Plan — User Login Feature

| Field | Detail |
|-------|--------|
| **Document ID** | TP-LOGIN-001 |
| **Author** | Bharath Kumbarkar |
| **Status** | Approved |
| **Related Requirement** | REQ-AUTH-01, REQ-AUTH-02 |

## 1. Objective
Verify that the login feature authenticates valid users, rejects invalid credentials, and handles
edge cases (lockout, empty fields, session handling) securely and consistently across supported
browsers and the Android app.

## 2. Scope

**In scope**
- Valid / invalid credential handling
- Field validation and inline error messages
- Account lockout after repeated failures
- "Remember me" and session persistence
- Cross-browser (Chrome, Firefox, Edge) and Android app parity

**Out of scope**
- Password reset flow (covered in TP-AUTH-002)
- Social / SSO login

## 3. Test Approach
Manual functional and regression testing across Agile sprints. Test cases authored and executed in
Zephyr Scale; defects logged and tracked in JIRA through the full defect lifecycle.

## 4. Test Environment
| Layer | Configuration |
|-------|---------------|
| Browsers | Chrome (latest), Firefox (latest), Edge (latest) |
| Mobile | Android 12 / 13 |
| Backend | Staging API |
| Data | Dedicated QA test accounts |

## 5. Entry & Exit Criteria
- **Entry:** Build deployed to staging, smoke test passed, test data available.
- **Exit:** 100% of P1/P2 cases executed, no open Critical/High defects, regression suite green.

## 6. Risks
- Third-party auth latency on staging may cause intermittent timeouts → mitigate with retries and
  log capture.

## 7. Deliverables
Test cases, execution report, defect log, and a requirements traceability matrix.
