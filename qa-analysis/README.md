# QA Analysis - Team Task Board v1.0.0

design-analysis.md contains a writeup of the design implied by the jira tickets TTB-0 through TTB-9

Firstly, there's a quick "follow up with an engineer" section to: 
- request a means of simulating API failure in v1.1 similar to what the fake API provides
- confirm whether stable sort (mentioned in TTB-7) is desired behavior (something to test and enforce) or simply a description of current behavior in an edge case

## Summary

**Recommendation:** Do not ship v1.0.0 - 7 spec violations found  
**Test Coverage:** 9 unit tests added (3 bugs caught automatically)  
**Next Steps:** Fix critical bugs, add tests to CI/CD

See `bug-report.md` for detailed findings.

# New Manual Tests and Manual Test Strategy
A few manual test suites have been created from these tickets.

We can combine the acceptance criteria from the tickets into a comprehensive acceptance test for v1.0.0

We can write one or two checks per ticket and combine those into a smoke test

At the bottom of the design-analysis.md file, checks have been grouped into feature categories, 
This will help the team provide focused coverage in future situations where risky or systemic changes have been made to a specific feature.

Any bugs found have been recorded in the bug-report.md file.
Additionally, a quick summary of the findings for version 1.0.0 and recommendations have been provided.

See the team-task-board/QA.md file for more information on automated tests.