
# Week 1 and Week 2 - Test Cases

CAPACITI Online Register

19 planned test cases: 16 positive and 3 negative.

## TC001 - Valid login

**Type:** Positive testing

**Steps:** Enter a registered email and the correct password, then log in.

**Expected result:** The dashboard for the user’s role opens.

## TC002 - Invalid password

**Type:** Negative testing

**Steps:** Enter a registered email and an incorrect password, then try to log in.

**Expected result:** The system rejects the login.

## TC003 - Candidate check-in

**Type:** Positive testing

**Steps:** Log in as a candidate and click Check-in.

**Expected result:** The attendance record and check-in time are saved on the mentor side.

## TC004 - Candidate check-out

**Type:** Positive testing

**Steps:** After checking in, click Check-out.

**Expected result:** The check-out time is saved on the attendance record.

This test description was restored from the earlier test case draft; execution still needs confirmation.

## TC005 - Submit WFH request

**Type:** Positive testing

**Steps:** Log in as a candidate, enter the date and reason for working from home, provide any required supporting information and submit.

**Expected result:** The request is saved and available for the mentor to review.

## TC006 - Incomplete WFH request

**Type:** Negative testing

**Steps:** Start a WFH request, leave the required information blank and try to submit it.

**Expected result:** The system does not accept the incomplete request.

## TC007 - Approve WFH request

**Type:** Positive testing

**Steps:** Log in as a mentor, open a pending WFH request and approve it. Check the request status.

**Expected result:** The request status changes to approved.

## TC008 - Decline WFH request

**Type:** Positive testing

**Steps:** Log in as a mentor, open another pending WFH request and decline it.

**Expected result:** The request status changes to declined.

## TC009 - Log a daily task

**Type:** Positive testing

**Steps:** Log in as a candidate, enter the details of a task worked on during the day and save the ticket.

**Expected result:** The daily ticket is saved.

## TC010 - Report lateness

**Type:** Positive testing

**Steps:** Log in as a candidate, select lateness, enter the reason and submit the report.

**Expected result:** The lateness report is saved.

## TC011 - Report absence

**Type:** Positive testing

**Steps:** Log in as a candidate, select absence, enter the reason and submit the report.

**Expected result:** The absence report is saved.

## TC012 - Submit work

**Type:** Positive testing

**Steps:** Log in as a candidate, select a supported file such as a certificate and submit it.

**Expected result:** The submission is saved.

## TC013 - Mentor views submissions

**Type:** Positive testing

**Steps:** Log in as a mentor and open the submissions of an assigned candidate who has submitted work.

**Expected result:** The mentor can view the candidate’s submitted work.

## TC014 - Scorecard and feedback

**Type:** Positive testing

**Steps:** Log in as a mentor, select a candidate, enter scorecard details and feedback, then save. Log in as that candidate and view the scorecard.

**Expected result:** The scorecard and feedback are saved and visible to the candidate.

## TC015 - Manage user accounts

**Type:** Positive testing

**Steps:** Log in as an administrator, register a test user with a valid CAPACITI email and check the user list.

**Expected result:** The new account is created and appears in the user list.

## TC016 - Manage cohorts

**Type:** Positive testing

**Steps:** Log in as an administrator, create a test cohort with valid details and check the cohort list.

**Expected result:** The new cohort is saved and appears in the cohort list.

## TC017 - Temporary password email

**Type:** Positive testing

**Steps:** Log in as a Super Admin, create a new user account with a valid CAPACITI email address and check whether the user receives a temporary password via email.

**Expected result:** The user account is created and the temporary password is sent to the registered email address.

## TC018 - Random status check-in

**Type:** Negative testing

**Steps:** Log in as a candidate without signing in for daily attendance. Wait for a random status check-in notification.

**Expected result:** The candidate should not receive a random status check-in notification if they have not signed in for attendance, assuming this is the intended attendance rule.

## TC019 - Password reset notification

**Type:** Positive testing

**Steps:** Open the login page, select Forgot Password, enter a registered email address and submit the request. Log in as a Super Admin and check the notifications and password reset requests.

**Expected result:** The Super Admin receives the password reset request and is able to process it so that the user can reset their password.
