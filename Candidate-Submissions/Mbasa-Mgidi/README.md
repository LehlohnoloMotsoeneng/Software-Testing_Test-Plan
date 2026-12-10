
# CAPACITI Online Register - Manual Testing

## 1. Test plan

For this practical I decided to use the CAPACITI Online Register system that we developed as INNO-Tech. We built it to help candidates register their attendance, apply to work from home, submit their work and report lateness or absence. Candidates can also log their daily tasks. Mentors can review attendance, WFH requests and submissions, and provide scorecards and feedback. Administrators manage user accounts and cohorts.

The aim of my testing is to check if the main features work and if the system handles incorrect information properly. I also want to check that candidates cannot access information that belongs to other users.

### Scope

# CAPACITI Online Register - Manual Testing

## 1. Test plan

For this practical I decided to use the CAPACITI Online Register system that we developed as INNO-Tech. We built it to help candidates register their attendance, apply to work from home, submit their work and report lateness or absence. Candidates can also log their daily tasks. Mentors can review attendance, WFH requests and submissions, and provide scorecards and feedback. Administrators manage user accounts and cohorts.

The aim of my testing is to check if the main features work and if the system handles incorrect information properly. I also want to check that candidates cannot access information that belongs to other users.

### Scope

I will focus on login, attendance, WFH requests, daily tickets, reports, submissions, scorecards, user accounts, cohorts and access permissions. I won't be doing performance or load testing for this practical.

### How I will test

I will test the system manually using both valid and invalid information. I will use a candidate, mentor and super admin account because each role has different features and permissions.

The planned test environment is Google Chrome, with React for the frontend, Java Spring Boot for the backend and MySQL for the database.

Before starting, the application and database need to be running and the test accounts need to be available. I will use test data so that real candidate records are not affected.

## 2. Test cases

### TC001 - Valid login

**Type:** Positive testing

**Steps:** Enter a registered email and the correct password, then log in.

**Expected result:** The dashboard for the user's role opens.

![Login page](screenshots/TC001-login.png)

![Candidate dashboard](screenshots/TC001-dashboard.png)

### TC002 - Invalid password

**Type:** Negative testing

**Steps:** Enter a registered email and an incorrect password, then try to log in.

**Expected result:** The system rejects the login.

![Invalid password](screenshots/TC002-invalid-password.png)

### TC003 - Candidate check-in

**Type:** Positive testing

**Steps:** Log in as a candidate and click Check-in.

**Expected result:** The attendance record and check-in time are saved at the mentor side.

![Candidate check-in](screenshots/TC003-check-in.png)

![Mentor status updates](screenshots/TC003-mentor-status.png)

### TC005 - Submit WFH request

**Type:** Positive testing

**Steps:** Log in as a candidate, enter the date and reason for working from home, provide any required supporting information and submit.

**Expected result:** The request is saved and available for the mentor to review.

![WFH request](screenshots/TC005-request.png)

![Mentor reviews request](screenshots/TC005-mentor-review.png)

### TC006 - Incomplete WFH request

**Type:** Negative testing

**Steps:** Start a WFH request, leave the required information blank and try to submit it.

**Expected result:** The system does not accept the incomplete request.

![WFH validation](screenshots/TC006-incomplete-request.png)

### TC007 - Approve WFH request

**Type:** Positive testing

**Steps:** Log in as a mentor, open a pending WFH request and approve it. Check the request status.

**Expected result:** The request status changes to approved.

![Approved WFH request](screenshots/TC007-approved.png)

### TC008 - Decline WFH request

**Type:** Positive testing

**Steps:** Log in as a mentor, open another pending WFH request and decline it.

**Expected result:** The request status changes to declined.

![Declined WFH request](screenshots/TC008-declined.png)

### TC009 - Log a daily task

**Type:** Positive testing

**Steps:** Log in as a candidate, enter the details of a task worked on during the day and save the ticket.

**Expected result:** The daily ticket is saved.

![Daily task](screenshots/TC009-daily-task.png)

### TC010 - Report lateness

**Type:** Positive testing

**Steps:** Log in as a candidate, select lateness, enter the reason and submit the report.

**Expected result:** The lateness report is saved.

![Lateness report](screenshots/TC010-lateness.png)

### TC011 - Report absence

**Type:** Positive testing

**Steps:** Log in as a candidate, select absence, enter the reason and submit the report.

**Expected result:** The absence report is saved.

![Absence report](screenshots/TC011-absence.png)

### TC012 - Submit work

**Type:** Positive testing

**Steps:** Log in as a candidate, select a supported file such as a certificate and submit it.

**Expected result:** The submission is saved.

![Candidate submission](screenshots/TC012-submission.png)

### TC013 - Mentor views submissions

**Type:** Positive testing

**Steps:** Log in as a mentor and open the submissions of an assigned candidate who has submitted work.

**Expected result:** The mentor can view the candidate's submitted work.

![Mentor views submissions](screenshots/TC013-mentor-submissions.png)

### TC014 - Scorecard and feedback

**Type:** Positive testing

**Steps:** Log in as a mentor, select a candidate, enter scorecard details and feedback, then save. Log in as that candidate and view the scorecard.

**Expected result:** The scorecard and feedback are saved and visible to the candidate.

![Mentor creates scorecard](screenshots/TC014-mentor-scorecard.png)

![Candidate views scorecard](screenshots/TC014-candidate-scorecard.png)

### TC015 - Manage user accounts

**Type:** Positive testing

**Steps:** Log in as an administrator, register a test user with a valid CAPACITI email and check the user list.

**Expected result:** The new account is created and appears in the user list.

![Create user](screenshots/TC015-create-user.png)

![User list](screenshots/TC015-user-list.png)

### TC016 - Manage cohorts

**Type:** Positive testing

**Steps:** Log in as an administrator, create a test cohort with valid details and check the cohort list.

**Expected result:** The new cohort is saved and appears in the cohort list.

*Screenshot evidence pending.*

## 3. Test execution records



- TC001: Correct dashboard opened. - Reported pass
- TC002: Login rejected. - Reported pass
- TC003: Check-in time recorded. - Reported pass
- TC004: Check-out time recorded. - Reported pass
- TC005: WFH request saved for review. - Reported pass
- TC006: Incomplete request rejected. - Reported pass
- TC007: Request status changed to approved. - Reported pass
- TC008: Request status changed to declined. - Reported pass
- TC009: Daily ticket saved. - Reported pass
- TC010: Lateness report saved. - Reported pass
- TC011: Absence report saved. - Reported pass
- TC012: Work submitted successfully. - Reported pass
- TC013: Candidate submission displayed. - Reported pass
- TC014: Scorecard and feedback saved and displayed. - Reported pass
- TC015: Test account created. - Reported pass
- TC016: Test cohort created. - Reported pass

### Summary

- Total planned test cases: 16
- Reported passes: 16
- Reported failures: 0
- Reported pass rate: 100%

## 4. Initial defect log

No defects have been reported so far. 

## Conclusion

For this practical I focused on 16 planned test cases for the candidate, mentor and administrator features of our CAPACITI system. The system is reported to be working, including its handling of invalid information. Screenshots have been included to provide evidence of testing, although some results still need confirmation.

I will focus on login, attendance, WFH requests, daily tickets, reports, submissions, scorecards, user accounts, cohorts and access permissions. I won't be doing performance or load testing for this practical.

