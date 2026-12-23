# CivicBridge — QA Test Summary Report

## 1. Project Information

- **Project Name:** CivicBridge
- **Project Description:** A web-based civic issue reporting and tracking platform.
- **Testing Type:** Manual Software Testing
- **Testing Phase:** Functional, Negative, Boundary, Security and Regression Testing
- **Testing Environment:** Windows, Google Chrome, Flask, SQLite
- **Testing Status:** Completed

## 2. Testing Objectives

The objective of testing was to evaluate the functionality, reliability, usability and basic security of CivicBridge.

The testing focused on verifying that:

- Citizens can register, log in and manage their reports.
- Representatives can access the dashboard and resolve reports.
- Search and status filters work correctly.
- Unauthorized users cannot access restricted operations.
- Input validation and session management behave as expected.
- Previously working functionality remains intact after defect fixes.

## 3. Test Execution Summary

A total of 25 manual test cases were executed during the testing phase.

| Result | Count |
|---|---:|
| Passed | 20 |
| Failed | 1 |
| Partially Verified | 4 |
| **Total** | **25** |

### 3.1 Areas Tested

The following areas were covered:

- User registration and authentication
- Report creation, editing and deletion
- Citizen ownership and access restrictions
- Representative dashboard and report resolution
- Search and status filtering
- Empty and whitespace-only input validation
- Description length boundary testing
- CSRF protection checks
- Logout and session protection
- UI and navigation

### 3.2 Partially Verified Test Cases

Four test cases were not fully verified:

- **TC_012:** Backend rejection of resolving an already resolved report was not independently verified.
- **TC_017:** The direct GET request returned HTTP 405, so the ownership restriction through the POST deletion route was not conclusively verified during the original execution.
- **TC_020:** Acceptance of a description containing exactly 1,999 characters was not conclusively confirmed.
- **TC_023:** CSRF implementation and token submission were inspected, but rejection of missing or invalid tokens was not tested.

## 4. Defect Identification and Resolution

During manual testing, one defect was identified.

### BUG_001 — Delete Operation Returns 405 Method Not Allowed

- **Affected Feature:** Citizen – My Reports
- **Severity:** Medium (provisional)
- **Expected Result:** A Citizen should be able to delete their own Pending report.
- **Actual Result:** Clicking the Delete link returned HTTP 405 Method Not Allowed. The report remained in the database.

### Root Cause

The Delete action was implemented using an HTML anchor tag, which sends a GET request. However, the backend deletion route accepted POST requests only.

### Fix Implemented

The Delete link was replaced with a POST form containing a CSRF token and a confirmation prompt.

### Retesting Result

After implementing the fix, the deletion operation was tested again through the My Reports page. The report was successfully deleted.

- **Defect Status:** Fixed and Closed
- **Retest Result:** PASS
- **Tracking:** GitHub Issues — BUG_001

## 5. Regression Testing

Regression testing was performed after fixing BUG_001 to ensure that the changes did not negatively affect existing functionality.

| Test ID | Test Scenario | Result |
|---|---|---|
| REG_001 | Edit own Pending report | PASS |
| REG_002 | Edit own Resolved report | PASS |
| REG_003 | Delete another Citizen's report | PASS |
| REG_004 | Representative dashboard and Resolve functionality | Previously Verified |
| REG_005 | Search and status filters | PASS |

The regression checks confirmed that the tested report-management, access-control, search and filtering functionality continued to work.

Note: Representative functionality was verified during the original Day 2 testing and was not rerun after the fix.

## 6. Testing Limitations

- Testing was performed manually; automated testing was not included.
- Missing and invalid CSRF token rejection was not independently tested.
- Some test cases were only partially verified, as documented in Section 3.
- Testing was limited to the documented functionality and environment.

## 7. Final Conclusion

Manual QA testing of CivicBridge was completed across the documented functional, negative, boundary, security and regression scenarios.

One defect affecting report deletion was identified, investigated, fixed and successfully retested. The regression checks also confirmed that the tested existing functionality continued to work.

Four original test cases remained partially verified. These limitations have been documented transparently.

Overall, the testing provided useful validation of CivicBridge's core functionality and identified an important issue that was corrected before the QA phase was closed.