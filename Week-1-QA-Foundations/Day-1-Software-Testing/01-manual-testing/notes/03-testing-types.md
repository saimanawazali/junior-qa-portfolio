# Task 3 — Types of Software Testing

## 1. Functional Testing

**Definition:** Testing whether software performs its required functions correctly.

**Example:** Checking whether a user can log in with valid credentials.

## 2. Non-Functional Testing

**Definition:** Testing quality characteristics of software, such as performance, security and usability.

**Example:** Checking how quickly a login request responds.

## 3. Smoke Testing

**Definition:** Checking essential functionality to determine whether a build is suitable for further testing.

**Example:** Checking that the website opens and its main features are accessible.

## 4. Retesting (Confirmation Testing)

**Definition:** Testing a previously reported defect again after a fix to verify that the defect has been resolved.

**Example:** Checking whether a previously failing discount calculation now works.

## 5. Regression Testing

**Definition:** Testing previously working functionality after a change to detect unintended effects.

**Example:** Checking that checkout still works after changes to shopping-cart calculations.

---

## Practical Exercise

### Scenario 1

A developer fixes a bug that prevented users from resetting their passwords.

**Testing type: Retesting&#x20;**

**Reason: Checking the developer have fixed bug and its passing the test previously failed.**

### Scenario 2

After updating the shopping cart, you check whether users can still complete payments.

**Testing type: Regression Testing**

**Reason: Checking that bug fixed do not have unintended effect on the complete functionality.**

### Scenario 3

A new website build is delivered, and you quickly check whether the website loads, login works, and products are displayed before starting detailed testing.

**Testing type: Smoke Testing**

**Reason: Checking the system build is ready for detailed testing.**

##
