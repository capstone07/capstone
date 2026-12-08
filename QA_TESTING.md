# QA Testing & Automation

## 1. Project Overview

The Vendor & Purchase Order Manager is a full-stack business application designed to help an organization manage vendors, purchase orders, invoices, payments, contracts, budgets, inventory, notifications, and audit logs from a single system.

The project is built for an enterprise-style procurement workflow. It has:

- A React frontend for user interaction
- An Express backend for business logic and API handling
- A MongoDB database for storing application data
- Role-based access control for different user types
- Authentication using JWT tokens
- Reporting and dashboard features for operational insights

Main user roles in the application include:

- Admin
- Manager
- Accountant
- Viewer

The key business modules in the project include:

- Vendor management
- Purchase order management
- Invoice and payment tracking
- Budgets and forecasting
- Inventory and contract tracking
- Notifications and audit logs

This project requires testing because the business rules are important and mistakes in vendor data, purchase orders, approval flows, or user permissions can create serious operational and financial issues. Quality assurance ensures that these workflows work correctly and that invalid data is blocked before it reaches the business process.

The QA assignment covers the critical functionality that was actually implemented in the repository: authentication, vendor workflows, purchase order workflows, API validation, UI validation, and negative scenario testing.

---

## 2. QA Objective

The purpose of the testing work in this project is to verify that the main business workflows work correctly and that the application behaves safely under both valid and invalid inputs.

The objective is to:

- Verify that important business processes work correctly
- Validate authentication and authorization behavior
- Confirm that vendor and purchase order APIs return the correct results
- Test the UI flow for login, form submission, and validation
- Check invalid inputs and negative cases
- Prevent regressions in critical workflows
- Automate repetitive checks to make testing repeatable
- Support CI/CD validation through the project pipeline configuration

This project focuses on the features that are actually implemented in the repository rather than on hypothetical or future modules.

---

## 3. Application Under Test

The application under test is a MERN-based system:

- Frontend: React + Vite + Tailwind CSS
- Backend: Node.js + Express.js
- Database: MongoDB with Mongoose
- Authentication: JWT-based login and protected routes
- API: REST-style endpoints under /api

### Application flow

A simple user flow is:

User → Frontend → Backend API → Database

Example:

1. The user logs in from the frontend.
2. The frontend sends a request to the backend API.
3. The backend checks credentials and validates access.
4. The backend reads or writes data in MongoDB.
5. The backend returns JSON data to the frontend.
6. The frontend updates the page and shows the result.

This is important for QA because testing must validate not just the frontend page, but also the API and database behavior behind it.

### Main modules relevant to QA

- Authentication and user access
- Vendor management
- Purchase order management
- Approval flow for purchase orders
- Validation logic for required fields
- Browser-based user interaction

---

## 4. Testing Scope

### In Scope

The following areas were actually tested in this project:

- Authentication
- Valid and invalid login
- Protected route authorization
- Vendor creation and listing
- Vendor update and delete operations
- Purchase order creation
- Purchase order filtering
- Purchase order approval workflow
- Late delivery detection
- Overspending alert check
- UI login and validation
- Form validation in browser automation
- Negative scenarios and invalid payload handling

### Out of Scope

The following were not fully tested in this assignment or were not practical within the current scope:

- Full performance testing
- Full security penetration testing
- Large-scale cross-browser matrix testing beyond the configured Chromium project
- End-to-end testing for every module such as invoices, finance, accounting, and inventory
- Production deployment validation against live external services
- Full visual regression testing

This document is intentionally honest about the limits of the current test coverage.

---

## 5. Testing Types Implemented

| Testing Type | What It Means | What I Did in This Project |
| --- | --- | --- |
| Functional Testing | Checking whether each feature works as expected | Verified login, vendor creation, purchase order creation, and business validation logic |
| API Testing | Validating backend endpoints, request/response behavior, and status codes | Automated backend tests using Supertest against Express routes |
| UI Testing | Checking user actions in the browser | Verified login and form behavior with Playwright |
| End-to-End Testing | Testing user flows across frontend and backend together | Used Playwright to test login, vendor workflow, and purchase order workflow |
| Negative Testing | Verifying invalid input and incorrect behavior is handled safely | Tested wrong passwords, missing required fields, unauthorized access, and invalid payloads |
| Regression Testing | Making sure critical flows still work after changes | Ran the implemented API and UI suites together to confirm no current regressions |
| Validation Testing | Confirming input rules and business rules are enforced | Checked required fields, vendor selection, date validation, and approval order rules |

---

## 6. Tools & Technologies Used

| Tool | Purpose | Where Used |
| --- | --- | --- |
| Node.js | JavaScript runtime for the project and tests | Backend and frontend execution |
| Jest | JavaScript test runner for unit/API testing | server/tests/api/*.test.js |
| Supertest | Library for testing HTTP endpoints | API tests for auth, vendors, and purchase orders |
| Playwright | Browser automation for UI and end-to-end test flows | client/tests/e2e/*.spec.cjs |
| MongoDB Memory Server | In-memory MongoDB for isolated test data | server/tests/setup.js and client/tests/e2e/helpers/testServer.cjs |
| React + Vite | Frontend application and test server | client package |
| Express.js | Backend API framework | server/server.js |
| Jenkins | CI pipeline configuration | Jenkinsfile |

### Playwright

Playwright is a browser automation framework used to open the application, simulate user actions, click buttons, fill forms, and verify results on the webpage.

In this project, Playwright is used for:

- Login validation
- Purchase order creation flow
- Purchase order validation error flow
- Vendor creation flow
- Vendor form validation

### Jest

Jest is a testing framework used to run JavaScript tests and assert expected results.

In this project, Jest is used for:

- Auth API validation
- Vendor API validation
- Purchase order API validation
- HTTP status checks and response assertions

### Supertest

Supertest is a library used to send HTTP requests to the Express application during automated tests.

In this project, it is used to test:

- /api/auth/login
- /api/auth/me
- /api/vendors
- /api/purchase-orders

### Node.js

Node.js is the runtime used to run both the backend server and the automated test commands.

### Jenkins

Jenkins is configured in the repository with a Jenkinsfile that installs dependencies, validates the app, runs smoke tests, and configures deployment hooks. It is an implementation of CI/CD for this project, though the pipeline was reviewed from the repository rather than executed in this environment.

---

## 7. QA Automation Architecture

The automated tests are organized in a practical structure that separates API and UI work.

```text
server/
├── tests/
│   ├── api/
│   │   ├── auth.test.js
│   │   ├── vendors.test.js
│   │   └── purchaseOrders.test.js
│   ├── setup.js
│   └── utils/
│       └── testHelpers.js
client/
├── tests/
│   └── e2e/
│       ├── login.spec.cjs
│       ├── purchaseOrders.spec.cjs
│       ├── vendors.spec.cjs
│       └── helpers/
│           └── testServer.cjs
├── playwright.config.cjs
└── package.json
```

### Responsibility of each part

- server/tests/api/: backend API test files
- server/tests/setup.js: MongoDB test setup and cleanup
- server/tests/utils/testHelpers.js: reusable API test helpers
- client/tests/e2e/: browser-based test files
- client/tests/e2e/helpers/testServer.cjs: startup/shutdown helper for test server
- playwright.config.cjs: Playwright browser configuration and HTML/JUnit reporting

### Test flow

```text
Test -> Application -> Assertion -> Result
```

Example:

- A test sends a request to /api/auth/login
- The Express app processes the request
- The test checks a status code and response body
- The test passes or fails based on the result

This is the basic automation pattern in this project.

---

## 8. Test Scenarios

### Authentication

Implemented scenarios include:

- Valid login returns a JWT token
- Invalid credentials return a 401 response
- Authenticated user data is returned successfully
- Protected routes reject requests without a token

### Vendor Management

Implemented scenarios include:

- Create vendor as admin
- Search vendors by name
- Update vendor details
- Prevent a viewer from creating a vendor
- Delete vendor as admin
- Validate missing required fields in vendor creation
- UI vendor creation and search flow

### Purchase Orders

Implemented scenarios include:

- Create purchase order for an existing vendor
- Calculate item totals correctly
- Filter purchase orders by status
- Detect late delivery when actual date exceeds expected date
- Submit and approve workflow in the correct order
- Reject approval when not submitted yet
- Detect overspending against historical prices
- Validate invalid purchase order payloads

---

## 9. API Testing

API testing means validating business logic through HTTP requests and responses. It is important because the frontend can look correct while the backend still returns the wrong result, wrong status code, or missing validation.

### APIs tested in this project

| API | Method | Scenario | Expected Result |
| --- | --- | --- | --- |
| /api/auth/register | POST | Register new user | 201 and token returned |
| /api/auth/login | POST | Valid login | 200 and JWT returned |
| /api/auth/login | POST | Invalid login | 401 |
| /api/auth/me | GET | Valid token | 200 and user profile returned |
| /api/auth/me | GET | No token | 401 |
| /api/vendors | POST | Create vendor as admin | 201 |
| /api/vendors | GET | Search vendors by name | 200 |
| /api/vendors/:id | PUT | Update vendor | 200 |
| /api/vendors/:id | DELETE | Delete vendor | 200 |
| /api/purchase-orders | POST | Create purchase order | 201 |
| /api/purchase-orders | GET | Filter by status | 200 |
| /api/purchase-orders/:id/delivery | PUT | Mark delivered with late date | 200 |
| /api/purchase-orders/:id/submit | POST | Submit purchase order | 200 |
| /api/purchase-orders/:id/approve | POST | Approve purchase order | 200 |
| /api/purchase-orders/overspending-check | POST | Check overspending | 200 |

### HTTP status codes used

- 200: Request was successful
- 201: Resource created successfully
- 400: Bad request or invalid business action
- 401: Unauthorized / missing or invalid token
- 403: Forbidden due to insufficient role permissions
- 404: Resource not found
- 500: Server-side error or validation failure in current API behavior

### Important API validation behavior

The tests confirm that:

- Users with the wrong role are denied access
- Required vendor/purchase order data is validated
- Approval workflow follows the intended order
- Historical price alerts are triggered for overspending
- Invalid data returns the expected message and status code

---

## 10. UI / End-to-End Testing

UI automation means testing the application exactly as a user would use it in the browser. The actual browser tests in the project open the application, log in, navigate pages, fill forms, click buttons, and verify page content.

The UI tests cover these flows:

```text
Login
↓
Open dashboard
↓
Navigate to Vendor page or Purchase Orders page
↓
Fill required fields
↓
Submit form
↓
Verify success or validation message
```

### Actual end-to-end scenarios implemented

- Login with valid credentials and open dashboard
- Login with invalid credentials shows error
- Create a vendor from the Vendors page
- Search vendor by name
- Validate required vendor fields before save
- Create purchase order for an existing vendor
- Validate vendor and delivery date before save

End-to-end testing is important because it covers the full user journey, not only the backend response. It helps detect issues such as broken forms, navigation problems, incorrect labels, and validation messaging.

---

## 11. Positive & Negative Testing

### Positive Testing

Positive testing checks that valid inputs produce successful results.

Actual positive tests include:

- Successful user registration
- Successful login with valid credentials
- Successful vendor creation by admin
- Successful vendor search by name
- Successful vendor update
- Successful purchase order creation
- Successful purchase order approval after submission
- Successful overspending check with known price data

### Negative Testing

Negative testing checks that invalid inputs or invalid actions are handled safely.

Actual negative tests include:

- Invalid login credentials return 401
- Missing token returns 401
- Viewer role cannot create vendor and gets 403
- Missing required vendor fields trigger validation error
- Purchase order approval without prior submission returns 400
- Empty or invalid payloads return expected server error handling
- Form validation prevents save when required vendor or PO fields are missing

This is important because software must fail safely when users give invalid input or perform unauthorized actions.

---

## 12. Test Cases

The repository contains real automated tests for the implemented workflows. The main cases are summarized below.

| ID | Module | Test Scenario | Type | Expected Result | Status |
| --- | --- | --- | --- | --- | --- |
| API-01 | Authentication | Register new user | Functional/API | User created; token returned | Pass |
| API-02 | Authentication | Login with valid credentials | Functional/API | JWT returned | Pass |
| API-03 | Authentication | Login with invalid credentials | Negative/API | 401 response | Pass |
| API-04 | Authentication | Access protected route without token | Negative/API | 401 response | Pass |
| API-05 | Vendor | Create vendor as admin | Positive/API | 201 and vendor created | Pass |
| API-06 | Vendor | Search vendors by name | Positive/API | Filtered result returned | Pass |
| API-07 | Vendor | Update vendor as manager | Positive/API | Data changes successfully | Pass |
| API-08 | Vendor | Viewer cannot create vendor | Negative/API | 403 response | Pass |
| API-09 | Vendor | Delete vendor | Positive/API | Vendor removed and 404 on re-fetch | Pass |
| API-10 | Vendor | Missing required fields | Negative/API | Validation error or 500 current API behavior | Pass |
| API-11 | Purchase Orders | Create purchase order and calculate totals | Positive/API | TotalAmount and per-item totals correct | Pass |
| API-12 | Purchase Orders | Filter by status | Positive/API | Matching orders returned | Pass |
| API-13 | Purchase Orders | Late delivery detection | Positive/API | isLateDelivery true | Pass |
| API-14 | Purchase Orders | Submit then approve flow | Positive/API | ApprovalStatus moves correctly | Pass |
| API-15 | Purchase Orders | Approve before submit | Negative/API | 400 response | Pass |
| API-16 | Purchase Orders | Overspending check | Positive/API | hasAlerts true | Pass |
| API-17 | Purchase Orders | Invalid payload | Negative/API | Validation error or 500 expected message | Pass |
| UI-01 | Login | Valid login opens dashboard | UI/E2E | Dashboard visible | Pass |
| UI-02 | Login | Invalid credentials show error | Negative/UI | Error handled without login | Pass |
| UI-03 | Vendor | Create and search vendor from UI | UI/E2E | Vendor appears and filters correctly | Pass |
| UI-04 | Vendor | Required vendor fields validation | Negative/UI | Validation message visible | Pass |
| UI-05 | Purchase Orders | Create purchase order from UI | UI/E2E | Purchase order created and displayed | Pass |
| UI-06 | Purchase Orders | Required PO fields validation | Negative/UI | Validation error message visible | Pass |

The actual implementation is present in the files under server/tests/api and client/tests/e2e.

---

## 13. Test Execution Results

The following test executions were run and verified in the current workspace.

### Backend API Test Execution

Command executed:

```bash
cd server
npm test -- --runInBand
```

Actual result:

- 3 test suites passed
- 18 tests passed
- 0 failed
- 0 skipped

### Frontend UI/E2E Test Execution

Command executed:

```bash
cd client
npm run test:e2e
```

Actual result:

- 6 tests passed
- 0 failed
- 0 skipped

### Execution date

Date of verification: 2026-08-31

### Notes

During the Playwright run, React Router future flag warnings appeared in the console output, but they did not fail the tests and did not block the application flow. The tests still passed.

No confirmed defect was found in the current test execution.

---

## 14. Defect / Bug Reporting

A defect is a problem in the application that causes incorrect behavior, poor user experience, or a mismatch between expected and actual results. In QA, defects are usually tracked with details such as:

- Defect ID
- Module
- Description
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Priority
- Status

### Severity

Severity describes how serious the defect is for the system.

Example:

- Critical: login system does not work
- Major: purchase order creation fails
- Moderate: validation message is unclear
- Minor: cosmetic UI issue

### Priority

Priority describes how quickly the defect should be fixed.

Example:

- High priority: login fails for all users
- Medium priority: a rare validation message does not match design
- Low priority: small text alignment issue

### Severity vs Priority example

A defect may be severe but not urgent if it happens only in a non-critical module. Another defect may have low severity but high priority if it affects a frequently used workflow.

### Current defect status

No confirmed defects were found in the current automated test run. The repository’s implemented tests passed as executed.

---

## 15. Assertions

An assertion is a check that compares the actual outcome of a test against the expected result.

In this project, assertions are used to confirm:

- Status codes are correct
- Response body contains the expected values
- UI text is visible
- URL is correct after a login action
- Validation message appears when required fields are missing

### Examples from the actual project

#### API assertion example

In auth.test.js, the login test checks that:

- response.status is 200
- response.body.email matches the created user
- response.body.role is admin
- response.body.token is a string

This validates that the login endpoint returns the correct data and token.

#### UI assertion example

In login.spec.cjs, the test checks that after login the page contains the dashboard heading and correct navigation items.

This validates that the user is not only logged in but also lands on the correct page.

#### Validation assertion example

In vendors.spec.cjs, the UI test clicks Create without required fields and expects a validation message like "Please fill in all required fields".

This confirms that the application blocks invalid submissions.

Assertions are important because they turn a test from a simple action into a real verification step.

---

## 16. Test Data & Test Isolation

The project uses dedicated test helpers to generate data safely and keep tests independent.

### How test data is created

- Unique email addresses are created using timestamp-based values.
- Test users are created with default roles such as admin, manager, and viewer.
- Vendors and purchase orders are created with helper functions.

### How tests are isolated

The setup files use MongoDB Memory Server to create an isolated test database.

In the backend setup:

- beforeAll connects to an in-memory Mongo database
- afterEach deletes all collections
- afterAll closes the database and stops the in-memory server

In the UI helper:

- startTestServer starts the application on a test port
- resetData removes all collections before each test
- stopTestServer closes the server after all tests

This helps ensure that one test does not accidentally depend on another test’s data.

---

## 17. CI/CD Integration

A Jenkins pipeline is configured in the repository through Jenkinsfile.

The actual pipeline includes these stages:

```text
Developer pushes code
↓
Jenkins starts pipeline
↓
Verify Node.js and tool versions
↓
Install server and client dependencies
↓
Validate server syntax and client build
↓
Run API smoke test against the backend
↓
Optionally validate Docker configuration
↓
Trigger Render/Vercel deployment hooks (main branch only)
```

This is useful because automation reduces manual mistakes, creates a repeatable release process, and prevents broken code from reaching deployment without checks.

Important note: the Jenkins configuration exists in the repository and was reviewed, but it was not executed in this local QA session. The test execution evidence in this document comes from the actual local runs of Jest and Playwright, not from a live Jenkins build.

---

## 18. Test Reports

The project includes report generation for the implemented automation.

### Jest reports

The server test configuration in jest.config.js defines a JUnit reporter:

- outputDirectory: test-results
- outputName: api-junit.xml

This creates XML results for CI or review.

### Playwright reports

The Playwright configuration in client/playwright.config.cjs defines:

- list reporter
- HTML reporter in client/playwright-report
- JUnit reporter in client/test-results/e2e-junit.xml

This makes it possible to view the browser test results in a readable HTML report and also export them to CI-friendly formats.

These reports are useful when evaluating passed or failed test results and when reviewing run details with stakeholders.

---

## 19. QA Workflow Used in This Assignment

This assignment followed a practical QA workflow from start to finish.

### Step 1 — Understand the application
I reviewed the project structure, backend routes, frontend pages, and the actual test files to understand what the business workflows were.

### Step 2 — Identify test scenarios
I focused on the workflows that were actually implemented and most important for business stability: authentication, vendor management, and purchase order management.

### Step 3 — Create test cases
I mapped scenarios into test cases based on real repository behavior and existing test files.

### Step 4 — Manual/Exploratory validation
The project was inspected to confirm the login, form, and validation behavior expected in the actual app.

### Step 5 — API automation
I validated backend flows using Jest and Supertest against Express routes.

### Step 6 — UI automation
I validated browser behavior using Playwright for login, vendor, and purchase order flows.

### Step 7 — Negative testing
I checked invalid credentials, unauthorized access, missing fields, and invalid payload handling.

### Step 8 — Execute tests
I ran the actual backend and UI suites to gather factual results.

### Step 9 — Analyze failures
No failures were found in the current execution, so the results remained valid and no fix cycle was required in this session.

### Step 10 — Reporting
The final output was documented in a professional QA report with evidence, tool usage, scope, limitations, and results.

### Step 11 — CI/CD review
The Jenkins pipeline was reviewed as part of the repository’s automation setup.

---

## 20. What I Learned From This Assignment

### QA Fundamentals

- Test scenarios and test cases are essential for meaningful validation
- Functional testing confirms expected business behavior
- Negative testing prevents invalid data from breaking the system
- Regression testing is important when new changes are introduced
- Defect reporting requires clarity about impact and urgency

### API Testing

- HTTP methods and endpoints must be tested realistically
- Status codes are important proof of correct behavior
- Authentication and authorization must be validated separately
- Request and response validation helps catch broken business logic

### UI Automation

- Browser automation is useful for verifying actual user actions
- Locators, clicks, form fills, and assertions are essential for real automation
- UI tests are especially useful for validating user experience and form rules

### Automation Engineering

- Test data should be unique and isolated
- Setup/cleanup logic reduces false failures
- Reports help document results clearly for reviewers

### CI/CD

- Automation is more useful when it is integrated into a repeatable pipeline
- Jenkins and automated builds help enforce quality checks before deployment

---

## 21. What I Should Learn Next

### Already used in this project

- QA fundamentals
- Functional testing
- API testing
- UI automation
- Negative testing
- Regression testing
- Assertions
- Test reporting
- CI/CD review

### Next skills to learn

1. Manual exploratory testing in more depth
2. Test case writing for larger enterprise applications
3. Postman for API testing and debugging
4. REST API design and HTTP semantics
5. Browser dev tools and debugging techniques
6. JavaScript/TypeScript testing best practices
7. Advanced Playwright features like page objects and retries
8. Better test data management strategies
9. Database validation and SQL testing
10. GitHub workflow and project automation
11. Jenkins pipeline optimization
12. Performance testing basics
13. Security testing basics
14. Accessibility testing basics

This roadmap is realistic and suited to this assignment. It does not pretend that all advanced testing skills are already complete.

---

## 22. Interview Preparation From This Project

### How I Would Explain This Project in an Interview

This project is a Vendor and Purchase Order Manager built with React on the frontend, Express on the backend, and MongoDB for storage. As part of my QA work, I focused on the most important workflows: login and authentication, vendor management, and purchase order management. I used Jest and Supertest to automate API testing, and Playwright for browser-based end-to-end testing. I validated both positive and negative scenarios, including invalid credentials, unauthorized access, missing required fields, and approval workflow rules. I also reviewed the Jenkins pipeline to understand how automation fits into CI/CD. The main learning from this project was how to design tests, create assertions, isolate test data, and document test results clearly.

### 10 Questions an Interviewer Could Ask

1. Why did you choose Playwright for this project?
   - Because the project has important UI flows such as login, vendor creation, and purchase order creation, and Playwright can simulate real browser behavior.

2. What APIs did you test?
   - Authentication endpoints, vendor endpoints, and purchase order endpoints were tested in the backend suite.

3. What is the difference between API testing and UI testing?
   - API testing validates HTTP requests and responses, while UI testing validates real user interaction in the browser.

4. How did you handle authentication in tests?
   - The tests created users and then logged in to receive JWT tokens. Protected API routes were validated with bearer tokens.

5. What assertions did you use?
   - Status codes, response body values, user roles, JWT existence, and page text visibility were asserted in the tests.

6. What negative test cases did you implement?
   - Invalid login, missing token, viewer permission denial, missing required fields, and wrong approval order.

7. How did you handle test data?
   - Test data was generated using helper functions and unique values, and the test database was reset between test runs.

8. How did you tell whether a failure was a bug or a test issue?
   - The failure was evaluated against the actual business rule and the test expectation. The current run had no confirmed failures, so there was no bug to classify.

9. How does Jenkins relate to this project?
   - The Jenkinsfile configures dependency installation, validation, smoke testing, and deployment hooks, making the test process repeatable in CI.

10. What would you improve next?
   - More API coverage, broader UI scenarios, database validation, and better parallel execution in CI.

---

## 23. Assignment Limitations

This project was tested honestly within the scope of the repository and current environment. The assignment has the following limitations:

- Limited time and scope compared with a full enterprise QA cycle
- No production or live customer data was used
- No large-scale performance testing was implemented
- No full security penetration assessment was performed
- No full cross-browser matrix beyond the configured Chromium project was executed
- No broad validation of every feature in the system was performed

It is important to be transparent that the project was validated for the implemented business flows, not for every possible scenario in an enterprise system.

---

## 24. Future Improvements

The following are realistic future improvements and are clearly marked as future work, not completed work:

### Future Improvement

- Add deeper API coverage for invoices, finance, payments, and accounting flows
- Add more UI tests for budgets, reports, dashboards, and notifications
- Extend browser coverage to Firefox and WebKit
- Add more structured test data management with fixtures and factories
- Add automated negative tests for edge-case validation and boundary values
- Add parallel execution in CI to reduce test time
- Improve HTML/JUnit reporting and clearer pass/fail summaries
- Implement performance and load testing for APIs
- Implement security testing for authentication and permission checks
- Add visual regression testing for major pages

These are valuable next steps, but they were not the current state of the repository at the time of this QA work.

---

## 25. Final QA Summary

This project was reviewed and test-validated using the actual automation that exists in the repository. The implemented QA scope covered authentication, vendor management, and purchase order workflows across both backend API tests and browser UI tests.

The main tools used were:

- Jest for backend validation
- Supertest for API request testing
- Playwright for end-to-end browser automation
- MongoDB Memory Server for isolated test data
- Jenkins configuration for CI pipeline review

The verified results from this session are:

- Backend: 3 test suites passed, 18 tests passed, 0 failed
- Frontend: 6 tests passed, 0 failed

This confirms that the implemented QA automation in the current project is functioning for the tested workflows. The project demonstrates practical QA work in functional testing, API testing, UI automation, negative testing, and reporting. It also shows where future improvements are still useful, especially in broader business-module coverage and more advanced CI/CD automation.

Overall, the current QA state of the project is a PASS for the implemented and verified workflows.
