
# Week 1 and Week 2 - Test Execution Results

CAPACITI Online Register

During Week 1, I focused on testing the main features of the system. During Week 2, I continued testing and identified three issues related to temporary passwords, random status check-ins and password resets.

## Execution records

### Week 1

- TC001: Correct dashboard opened. - Pass
- TC002: Login rejected. - Pass
- TC003: Check-in time recorded. - Pass
- TC004: Check-out time recorded. - Reported pass (evidence pending)
- TC005: WFH request saved for review. - Pass
- TC006: Incomplete request rejected. - Pass
- TC007: Request status changed to approved. - Pass
- TC008: Request status changed to declined. - Pass
- TC009: Daily ticket saved. - Pass
- TC010: Lateness report saved. - Pass
- TC011: Absence report saved. - Pass
- TC012: Work submitted successfully. - Pass
- TC013: Candidate submission displayed. - Pass
- TC014: Scorecard and feedback saved and displayed. - Pass
- TC015: Test account created. - Pass
- TC016: Test cohort created. - Reported pass (evidence pending)

The Week 1 results are carried over from the initial testing records.

### Week 2

## TC017 - Temporary password email

**Expected result:** The user receives a temporary password via email after their account is created.

**Actual result:** The account is created successfully, but the user does not receive a temporary password because email delivery is disabled.

**Status:** Fail

**Related defect:** BUG001

## TC018 - Random status check-in

**Expected result:** A candidate who has not signed in for attendance should not receive a random status check-in notification.

**Actual result:** The candidate receives a random status check-in notification even though they have not signed in for attendance.

**Status:** Reported fail (business rule confirmation pending)

**Related defect:** BUG002

## TC019 - Password reset notification

**Expected result:** The Super Admin receives a notification when a user requests a password reset.

**Actual result:** The system displays a message stating that the Super Admin will be notified, but the notification is not received.

**Status:** Reported fail (further investigation required)

**Related defect:** BUG003

## Testing summary

- Total planned test cases: 19
- Positive test cases: 16
- Negative test cases: 3
- Reported passed tests: 16
- Failed and reported failed tests: 3
- Reported pass rate: 84.21%
- Reported failure rate: 15.79%
- Open defects: 3
- Resolved defects: 0

## Conclusion

During Week 1, the main features of the CAPACITI Online Register were reported to be working as expected. However, further testing during Week 2 revealed three issues.

Two of the issues affect user account access, while the other affects attendance monitoring. These issues have been recorded in the defect log and still need to be investigated and fixed.

Once the defects have been resolved, I will retest the affected features and perform regression testing to make sure that the changes have not affected other parts of the system.

## Related documents

- [Test cases](../03-Test-Cases/Week-1-Test-Cases.md)
- [Manual testing evidence](../02-Manual-Testing/Week-1-Manual-Testing-Evidence.md)
- [Defect log](../04-Bug-Reports/Week-1-Initial-Defect-Log.md)
