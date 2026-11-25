# Login Page — Manual Test Cases

## Project Overview

**Application:** Hypothetical e-commerce login page

**Testing Type:** Manual Functional Testing

**Test Execution Status:** Not Started

### Requirements

- Users can log in using a registered email and correct password.
- An incorrect password must display an error message.
- Email and password fields are mandatory.

---

## TC-001: Login with Valid Credentials

**Precondition:** A registered and active user account exists.

**Test Steps:**
1. Open the login page.
2. Enter a valid registered email.
3. Enter the correct password.
4. Click the Login button.

**Expected Result:** The user should successfully log in and access the authenticated area.

**Actual Result:** Not recorded yet.

**Status:** NOT RUN

---

## TC-002: Login with Incorrect Password

**Precondition:** A registered and active user account exists.

**Test Steps:**
1. Open the login page.
2. Enter a valid registered email.
3. Enter an incorrect password.
4. Click the Login button.

**Expected Result:**
- The login attempt should be rejected.
- An error message should be displayed.
- The user should remain unauthenticated.

**Actual Result:** Not recorded yet.

**Status:** NOT RUN

---

## TC-003: Login with Empty Email and Password

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the login page.
2. Leave the email field empty.
3. Leave the password field empty.
4. Attempt to submit the login form.

**Expected Result:**
- The form should not permit a successful login.
- The required fields must not be accepted as valid input.

**Actual Result:** Not recorded yet.

**Status:** NOT RUN

**Note:** During execution, record whether the Login button is disabled or the form displays validation messages. The original requirements do not specify the exact validation-message wording.

---

## Test Execution Summary

| Test ID | Scenario | Status |
|---|---|---|
| TC-001 | Valid credentials | NOT RUN |
| TC-002 | Incorrect password | NOT RUN |
| TC-003 | Empty credentials | NOT RUN |

**Total Test Cases:** 3

**Executed:** 0

**Passed:** 0

**Failed:** 0

**Not Run:** 3

These test cases are learning exercises based on hypothetical requirements. No live application has been tested yet.
