# Task 4 — Positive, Negative and Exploratory Testing

## Application Under Test

Hypothetical user registration form.

### Requirements
- Email must have a valid format.
- Password must contain at least 8 characters.
- Email and password are mandatory.

## 1. Positive Testing

**Definition:** Testing software with valid inputs to check whether it behaves as expected.

**Test Data:**
- Email: abctest@gmail.com
- Password: test1234

**Expected Result:** Registration should be allowed if all applicable requirements are satisfied.

**Actual Result:** Not recorded.

**Status:** NOT RUN

## 2. Negative Testing

**Definition:** Testing how software handles invalid inputs or conditions.

**Test Data:**
- Email: Empty
- Password: abc1234test

**Expected Result:** Registration must be prevented because email is mandatory.

**Actual Result:** Not recorded.

**Status:** NOT RUN

## 3. Exploratory Testing

**Definition:** Testing by learning about the application while designing and executing tests.

**Exploration Objective:** Investigate how the registration form handles unusual email inputs.

**Inputs to Investigate:**
- Email containing spaces: `test user@example.com`
- Email with a plus sign: `user+test@example.com`
- Email with leading or trailing spaces: ` user@example.com `

**What I Would Observe:**
- Whether the form accepts or rejects each input.
- Whether validation feedback is displayed.
- Whether leading and trailing spaces are handled consistently.

**Follow-up Investigation:**

Based on the observations, I would try related email variations and compare their behaviour with the application's requirements.

**Actual Observations:** Not recorded.

**Status:** NOT RUN

## 4. What I Learned

- Positive testing checks valid inputs.
- Negative testing checks invalid inputs and error handling.
- Exploratory testing involves investigating software behaviour and adapting tests based on observations.

## Test Summary

These are planned learning exercises for a hypothetical registration form. No tests have been executed on a live application.
