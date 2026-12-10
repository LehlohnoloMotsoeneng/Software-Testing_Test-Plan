
# Week 1 and Week 2 - Defect Log

## CAPACITI Online Register

## Week 1

No defects were reported during the initial manual testing. However, some test results still needed confirmation.

## Week 2

During further testing of the system, I identified three issues related to user account creation, random status check-ins and password resets.

## BUG001 - Temporary password not sent

**Related test case:** TC017

**Module:** User account management

**Description:** When a Super Admin creates a new user account, the account is successfully created, but the user does not receive a temporary password via email.

**Steps to reproduce:**

1. Log in as a Super Admin.
2. Navigate to User Management.
3. Create a new user with a valid email address.
4. Check whether the user receives a temporary password.

**Expected result:** The user should receive a temporary password via email after the account is created.

**Actual result:** The account is created, but the system displays a message stating that email delivery is disabled and credentials were not sent.

**Severity:** High

**Priority:** High

**Status:** Open

**Impact:** New users cannot log in using the intended email-based onboarding process.

**Evidence:**

![Temporary password email failure](../02-Manual-Testing/screenshots/TC017-email-failure.png)

## BUG002 - Incorrect random status check-in

**Related test case:** TC018

**Module:** Attendance management

**Description:** A candidate receives a random status check-in notification even when they have not signed in for daily attendance.

**Steps to reproduce:**

1. Log in as a candidate.
2. Do not sign in for daily attendance.
3. Wait for a random status check-in notification.

**Expected result:** A candidate who has not signed in for attendance should not receive a random status check-in notification.

**Actual result:** The candidate receives a random status check-in notification even though their attendance status is marked as absent.

**Severity:** Medium

**Priority:** High

**Status:** Open - Business rule confirmation pending

**Impact:** This may cause confusion and affect the accuracy of candidate activity monitoring.

**Evidence:**

![Random status check-in](../02-Manual-Testing/screenshots/TC018-random-check-in.png)

## BUG003 - Password reset notification not received

**Related test case:** TC019

**Module:** Authentication and password management

**Description:** When a user requests a password reset, the system indicates that the Super Admin will be notified. However, the Super Admin does not receive the expected notification.

**Steps to reproduce:**

1. Navigate to the login page.
2. Click Forgot Password.
3. Enter a registered email address.
4. Submit the password reset request.
5. Log in as a Super Admin.
6. Check for the password reset notification.

**Expected result:** The Super Admin should receive the password reset request and be able to process it.

**Actual result:** The system displays a confirmation message, but the Super Admin reportedly does not receive the notification.

**Severity:** High

**Priority:** High

**Status:** Open - Further investigation required

**Impact:** Users may be unable to reset their passwords and regain access to their accounts.

**Evidence:**

![Password reset request](../02-Manual-Testing/screenshots/TC019-password-reset.png)

![Super Admin notifications](../02-Manual-Testing/screenshots/TC019-admin-notifications.png)

## Defect Classification

### Severity

- High: 2 defects
- Medium: 1 defect
- Low: 0 defects
- Critical: 0 defects

### Priority

- High: 3 defects
- Medium: 0 defects
- Low: 0 defects

## Defect Summary

- Total defects recorded: 3
- Open defects: 3
- Resolved defects: 0
- Closed defects: 0

## Conclusion

During Week 2, I identified three issues that were not recorded during the initial manual testing. Two of the issues affect user access, while the other affects attendance monitoring.

The defects still need to be investigated and fixed. Once they have been resolved, I will retest the affected features and perform regression testing to check that the fixes have not affected other parts of the system.
