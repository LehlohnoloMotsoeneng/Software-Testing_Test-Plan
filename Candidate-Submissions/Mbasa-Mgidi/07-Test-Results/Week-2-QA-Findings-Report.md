
# Week 2 - QA Findings Report

## CAPACITI Online Register

Prepared by: Mbasa Mgidi

## Introduction

During Week 2, I continued testing the CAPACITI Online Register, with more focus on identifying defects, reporting them and understanding their impact on the system.

## Testing findings

During the initial testing, the main features of the system were reported to be working. However, further testing revealed three issues that were not identified during Week 1.

The first issue was that newly registered users did not receive their temporary passwords via email.

The second issue was that candidates received random status check-in notifications even when they had not signed in for attendance.

The third issue was that the Super Admin did not receive the expected notification when a user requested a password reset.

## Testing summary

- Total planned test cases: 19
- Positive test cases: 16
- Negative test cases: 3
- Reported passed tests: 16
- Failed and reported failed tests: 3
- Reported pass rate: 84.21%
- Reported failure rate: 15.79%

Some individual results still need confirmation.

## Defect summary

- Total recorded defects: 3
- High severity: 2
- Medium severity: 1
- High priority: 3
- Open defects: 3
- Resolved defects: 0

## Recommendations

- Investigate the email configuration to ensure that new users receive their temporary passwords.
- Review the conditions used to trigger random status check-in notifications.
- Investigate how password reset requests and notifications are sent to the Super Admin.
- Perform retesting and regression testing after the defects have been fixed.
- Include more negative test cases in future testing.

## What I learned

During this practical, I learned that even when the main features of a system appear to be working, further testing can reveal issues that affect the user experience.

I also learned how to document defects, classify them according to severity and priority, and prepare regression test cases.

## Conclusion

Further testing helped me identify three issues within the CAPACITI Online Register. These issues have been documented and classified according to their impact on the system.

The defects still need to be investigated and resolved before the affected features can be retested.

## Related documents

- [Test Cases](../03-Test-Cases/Week-1-Test-Cases.md)
- [Manual Testing Evidence](../02-Manual-Testing/Week-1-Manual-Testing-Evidence.md)
- [Defect Log](../04-Bug-Reports/Week-1-Initial-Defect-Log.md)
- [Test Execution Results](Week-1-Test-Execution-Results.md)
- [Regression Testing](Week-2-Regression-Testing.md)
