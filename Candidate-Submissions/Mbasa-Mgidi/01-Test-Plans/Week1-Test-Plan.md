# Week 1 - Test Plan

## CAPACITI Online Register

For this practical I decided to use the CAPACITI Online Register system that we developed as INNO-Tech. We built it to help candidates register their attendance, apply to work from home, submit their work and report lateness or absence. Candidates can also log their daily tasks. Mentors can review attendance, WFH requests and submissions, and provide scorecards and feedback. Administrators manage user accounts and cohorts.

## Objectives

The aim of my testing is to check if the main features work and if the system handles incorrect information properly. I also want to check that candidates cannot access information that belongs to other users.

## Scope

I will focus on login, attendance, WFH requests, daily tickets, reports, submissions, scorecards, user accounts, cohorts and access permissions. I won't be doing performance or load testing for this practical. Access permissions are part of the wider scope, but a dedicated access restriction test still needs to be added.

## How I will test

I will test the system manually using both valid and invalid information. I will use a candidate, mentor and super admin account because each role has different features and permissions.

I will compare the actual results with the expected results and record whether each test passes or fails. I will take screenshots where possible and record any defects I find.

## Test environment

- Browser: Google Chrome
- Frontend: React
- Backend: Java Spring Boot
- Database: MySQL
- Test accounts: Candidate, Mentor and Super Admin

## Before testing

The application and database need to be running, the test accounts need to be available and the test cases need to be prepared. I will use test data so that real candidate records are not affected.

## Completion criteria

Testing will be complete when the planned tests have been executed or any blocked tests recorded, the results have been documented and any defects found have been logged. Any tests that still need confirmation will be noted.

## Risks and limitations

Limited time, unavailable test accounts or database connection problems may affect testing. I will focus on the main features first and use test accounts where possible.

## Deliverables

- [Test cases](../03-Test-Cases/Week-1-Test-Cases.md)
- [Manual testing evidence](../02-Manual-Testing/Week-1-Manual-Testing-Evidence(1).md)
- [Test execution results](../07-Test-Results/Week-1-Test-Execution-Results.md)
- [Initial defect log](../04-Bug-Reports/Week-1-Initial-Defect-Log.md)
