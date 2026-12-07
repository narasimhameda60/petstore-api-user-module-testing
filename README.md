# Petstore API – User Module: API Testing Documentation

API test documentation for the **User Management endpoints** of the [Swagger Petstore](https://petstore.swagger.io/#/user) REST API: test plans, 73 executed test cases with results, and sample requests and responses.
---

## 📁 Repository Structure

```
petstore-api-user-module-testing/
├── README.md
├── 01-test-plan/
│   ├── Petstore_API_Test_Plan.docx
│   └── TestPlan_User_Module_TP-USER-001.docx
├── 02-test-cases/
│   └── API_Test_Cases_User_Module.xlsx
└── 03-sample-requests-responses/
    └── API_Sample_Requests_Responses.docx
```

| Document | What it contains |
|---|---|
| [API Test Plan (v1.0)](01-test-plan/Petstore_API_Test_Plan.docx) | Detailed plan: objective, scope (8 endpoints), test types, environment, entry/exit criteria, test data, roles, risks, schedule and approval |
| [Test Plan TP-USER-001](01-test-plan/TestPlan_User_Module_TP-USER-001.docx) | Initial high-level plan for the User module: scope, approach, environment, entry/exit criteria, schedule and approvals |
| [API Test Cases](02-test-cases/API_Test_Cases_User_Module.xlsx) | Sheet **User - Test Cases**: 73 test cases (TC-USR-001 to TC-USR-073) with priority, endpoint, method, steps, test data, expected and actual results and status. Sheet **Summary**: pass/fail counts and test type breakdown |
| [Sample Requests and Responses](03-sample-requests-responses/API_Sample_Requests_Responses.docx) | Example request/response pairs for creating, fetching, updating and deleting a user |

---

## 🎯 Scope

**Endpoints under test**

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/user` | Create a user |
| POST | `/user/createWithArray` | Create users from an array |
| POST | `/user/createWithList` | Create users from a list |
| GET | `/user/login` | Log a user in |
| GET | `/user/logout` | Log the current user out |
| GET | `/user/{username}` | Fetch a user by username |
| PUT | `/user/{username}` | Update a user |
| DELETE | `/user/{username}` | Delete a user |

**Out of scope:** Pet and Store endpoints, UI testing, and penetration testing.

### Test types
Functional · Negative · Boundary / edge case · Security (basic) · Response time and non-functional checks · Data integrity

### Test environment
| Item | Details |
|---|---|
| Base URL | `https://petstore.swagger.io/v2` |
| Protocol | HTTPS |
| Content-Type | `application/json` |
| Authentication | `api_key` header (where applicable) |
| Environment | Public sandbox (shared test environment) |
| Tools | Swagger UI, Postman |

---

## 🧪 Test Case Coverage

| Endpoint | Method | Test cases | Count | Failed |
|---|---|---|:---:|:---:|
| `/user` | POST | TC-USR-001 – 012, 064, 065, 071 – 073 | 17 | 5 |
| `/user/createWithArray` | POST | TC-USR-013 – 017 | 5 | 2 |
| `/user/createWithList` | POST | TC-USR-018 – 020 | 3 | 2 |
| `/user/login` | GET | TC-USR-021 – 031, 062, 069 | 13 | 2 |
| `/user/logout` | GET | TC-USR-032 – 034 | 3 | 1 |
| `/user/{username}` | GET | TC-USR-035 – 042, 057, 059, 061, 063 | 12 | 2 |
| `/user/{username}` | PUT | TC-USR-043 – 050 | 8 | 2 |
| `/user/{username}` | DELETE | TC-USR-051 – 056 | 6 | 0 |
| `/user/{username}` | PATCH (unsupported method check) | TC-USR-058 | 1 | 0 |
| Cross-endpoint workflows (HTTPS, full lifecycle, data consistency) | Mixed | TC-USR-060, 066, 067, 068, 070 | 5 | 0 |
| **Total** | | | **73** | **16** |

| Test type | Count |
|---|:---:|
| Positive | 21 |
| Negative | 19 |
| Edge case | 12 |
| Security | 5 |
| Non-functional | 16 |
| **Total** | **73** |

**Priority split:** High – 41 · Medium – 26 · Low – 6

---

## 📊 Execution Summary

| Total | Passed | Failed | Pending | Pass rate |
|:---:|:---:|:---:|:---:|:---:|
| 73 | 57 | 16 | 0 | 78.1% |

Of the 16 failures, 11 are High priority and 5 are Medium.

### Key findings from the failed test cases

The Petstore sandbox does not enforce many validations, so these failures record where its actual behaviour differs from the expected behaviour written in the test cases.

| Area | Observed behaviour | Test cases |
|---|---|---|
| Missing input validation | Returns 200 instead of 400 for an empty body, invalid email, negative ID, special characters in username, empty array, invalid or null entries in a batch, and an empty PUT body | TC-USR-003, 005, 006, 009, 014, 015, 020, 046 |
| No uniqueness check | A duplicate username overwrites the existing user, in single and list requests | TC-USR-004, 019 |
| Login and logout | A wrong password and a different-case username still log in; logout without a session returns 200 | TC-USR-022, 025, 033 |
| Sensitive data exposure | `GET /user/{username}` returns the password in plain text | TC-USR-041 |
| Path and body handling | A PUT with a mismatched path and body username is accepted; a GET with a URL-encoded special-character username returns 200 | TC-USR-048, 039 |

---

## 🔁 Sample Requests and Responses

The [sample document](03-sample-requests-responses/API_Sample_Requests_Responses.docx) covers four operations:

| Operation | Request | Response |
|---|---|---|
| Create user | `POST /user` | `200` with the user ID in `message` |
| Get user details | `GET /user/{username}` | User object |
| Update user | `PUT /user/{username}` | `200` with the user ID in `message` |
| Delete user | `DELETE /user/{username}` | `200` with the username in `message` |

### Try it yourself
```bash
curl -X POST "https://petstore.swagger.io/v2/user" \
  -H "Content-Type: application/json" \
  -d '{"id": 101, "username": "testuser01", "firstName": "Test", "lastName": "User",
       "email": "testuser01@example.com", "password": "Test@1234", "phone": "9000000000", "userStatus": 1}'
```
Expected response: `{"code":200,"type":"unknown","message":"101"}`

---

## 🚀 How to Use This Repository

1. Read the **API Test Plan** for scope, approach and environment.
2. Open the **Test Cases** workbook for step-by-step cases and results, and check the **Summary** sheet for totals.
3. Use the **Sample Requests and Responses** to reproduce calls in Swagger UI or Postman.
4. Because the Petstore is a shared sandbox, use unique usernames when re-running tests.

---

## 👤 Author

**Narasimha Meda** – QA Engineer (Manual and Automation)
