# Test Cases — User Login (Web + Android)

Suite ID: **TC-LOGIN** · Related plan: TP-LOGIN-001 · Author: Bharath Kumbarkar

| ID | Title | Priority | Preconditions | Steps | Test Data | Expected Result |
|----|-------|----------|---------------|-------|-----------|-----------------|
| TC-LOGIN-01 | Login with valid credentials | P1 | Registered active account | 1. Open login page 2. Enter valid email + password 3. Click **Login** | valid@qa.test / Pass@123 | User is authenticated and redirected to dashboard |
| TC-LOGIN-02 | Login with invalid password | P1 | Registered active account | 1. Enter valid email 2. Enter wrong password 3. Click **Login** | valid@qa.test / wrong | Error "Invalid email or password"; user stays on login page |
| TC-LOGIN-03 | Login with unregistered email | P2 | — | 1. Enter unknown email + any password 2. Click **Login** | ghost@qa.test / Pass@123 | Generic error shown; no account enumeration leak |
| TC-LOGIN-04 | Empty email field validation | P2 | — | 1. Leave email blank 2. Enter password 3. Click **Login** | "" / Pass@123 | Inline error "Email is required"; form not submitted |
| TC-LOGIN-05 | Empty password field validation | P2 | — | 1. Enter email 2. Leave password blank 3. Click **Login** | valid@qa.test / "" | Inline error "Password is required" |
| TC-LOGIN-06 | Account lockout after 5 failures | P1 | Registered account | 1. Enter wrong password 5 times | valid@qa.test / wrong x5 | Account locked; message advises retry after cool-down |
| TC-LOGIN-07 | Password masking | P3 | — | 1. Type password 2. Observe field | Pass@123 | Characters masked; "show password" toggle reveals text |
| TC-LOGIN-08 | "Remember me" persists session | P2 | Valid account | 1. Login with "Remember me" 2. Close & reopen browser | valid@qa.test / Pass@123 | User remains logged in |
| TC-LOGIN-09 | Logout invalidates session | P1 | Logged-in session | 1. Click logout 2. Press browser back | — | User cannot access dashboard; redirected to login |
| TC-LOGIN-10 | SQL injection attempt is rejected | P1 | — | 1. Enter `' OR '1'='1` in email 2. Submit | `' OR '1'='1` | Input rejected/sanitized; no auth bypass |
| TC-LOGIN-11 | Cross-browser parity | P2 | — | Run TC-LOGIN-01 on Chrome, Firefox, Edge | valid@qa.test / Pass@123 | Consistent behavior on all browsers |
| TC-LOGIN-12 | Android app login parity | P2 | Android 12/13, app installed | Run TC-LOGIN-01 on Android app | valid@qa.test / Pass@123 | Same outcome as web; no layout clipping |

## Legend
- **P1** Critical · **P2** High · **P3** Medium
