
# CivicBridge — Software Test Plan

## 1. Project Information

Project Name: CivicBridge
Application Version: V1
Testing Type: Manual Software Testing
Testing Approach: Functional and Non-Functional Testing
Prepared By: Joel 
Application Technology: Python, Flask, SQLite

## 2. Testing Objectives

- Verify that all major application features work as expected.
- Identify functional defects.
- Verify role-based access restrictions.
- Validate input handling and security.
- Check user interface and responsiveness.
- Ensure fixes do not break existing functionality.

## 3. Scope of Testing

### In Scope

- User Registration and Login
- Citizen Report Management
- Representative Dashboard
- Report Status Management
- Search and Filtering
- Role-Based Authorization
- Input Validation and CSRF Protection
- Navigation and User Interface
- Responsive Layout

### Out of Scope

- GPS and live location tracking
- Push notifications
- Third-party integrations
- Large-scale load and stress testing
- Production deployment testing
- Features not implemented in V1

## 4. Types of Testing

1. Functional Testing
2. Negative Testing
3. Boundary Value Analysis
4. Equivalence Partitioning
5. Role-Based Access Testing
6. Security Testing
7. UI and Usability Testing
8. Regression Testing

## 5. Test Environment

Operating System: Windows
Browser: Google Chrome
Development Environment: VS Code
Backend: Python / Flask
Database: SQLite
Testing Tools:
- Browser Developer Tools
- GitHub Issues
- Excel / Google Sheets
- Manual testing

## 6. Entry Criteria

- Application is available and running.
- Major development activities are completed.
- Test requirements are identified.
- Test accounts and test data are available.
- Testing environment is prepared.

## 7. Exit Criteria

- All planned high-priority test cases are executed.
- Critical defects are resolved or documented.
- Failed test cases are retested.
- Regression testing is completed.
- Final test summary is prepared.

## 8. Risks and Mitigation

Risk: Existing test data may affect results.
Mitigation: Use controlled test accounts and records.

Risk: Unexpected application errors.
Mitigation: Record screenshots and reproduction steps.

Risk: Limited testing time.
Mitigation: Prioritize critical user workflows and security.

## 9. Testing Schedule

Day 1: Requirement Analysis, Test Planning and Test Case Design.

Day 2: Manual Test Execution and Defect Reporting.

Day 3: Retesting, Regression Testing and Test Closure.
