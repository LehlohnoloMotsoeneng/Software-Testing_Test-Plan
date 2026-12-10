
# Week 2 - Regression Testing

## CAPACITI Online Register

The purpose of regression testing is to check that existing features of the CAPACITI Online Register still work after changes have been made to fix the identified defects.

## Defects to be fixed

- BUG001 - Temporary password not sent via email.
- BUG002 - Random status check-in sent to an absent candidate.
- BUG003 - Password reset notification not received by the Super Admin.

## Retesting

After the defects have been fixed, I will repeat the following tests:

### TC017 - Temporary password email

Expected result: The user receives a temporary password after their account is created.

Status: Pending.

### TC018 - Random status check-in

Expected result: Random status check-ins are only sent to eligible candidates according to the attendance rules.

Status: Pending.

### TC019 - Password reset notification

Expected result: The Super Admin receives the password reset request and can process it.

Status: Pending.

## Regression test cases

### TC001 - Valid login

Check that registered users can still log in with their correct credentials.

Status: Pending.

### TC002 - Invalid password

Check that the system still rejects incorrect passwords.

Status: Pending.

### TC003 - Candidate check-in

Check that candidates can still register their attendance.

Status: Pending.

### TC005 - Submit WFH request

Check that candidates can still submit work-from-home requests.

Status: Pending.

### TC007 - Approve WFH request

Check that mentors can still approve work-from-home requests.

Status: Pending.

### TC015 - Manage user accounts

Check that administrators can still create user accounts.

Status: Pending.

## Summary

- Retest cases: 3
- Regression test cases: 6
- Total tests planned: 9
- Tests executed: 0

Regression testing will be completed once the identified defects have been fixed. Screenshots will be captured as evidence of the results.
