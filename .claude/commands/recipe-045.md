---
description: Analyze incidents and create root cause reports
---

Please help me analyze an incident and create a root cause report.

INCIDENT DETAILS:
"""
$ARGUMENTS
"""

If the INCIDENT DETAILS above shows "$ARGUMENTS" (meaning no data was provided), please:
1. Explain that no data was provided when they called the command
2. Inform them they can provide the information in several ways:
   - Type or paste it directly in their next message
   - Reference a file using @filename (e.g., @data.txt, @document.xlsx, @report.pdf)
   - Reference a URL using the URL directly (if the information is on a webpage)
   - Re-run the command with inline arguments: /recipe-045 <details>
3. Ask the user to provide the necessary information
4. Wait for them to share the details
5. Then proceed with the full analysis

Otherwise, proceed immediately with creating:

PLEASE CREATE:
1. INCIDENT SUMMARY - What happened
2. TIMELINE - Sequence of events
3. IMPACT - Consequences and affected parties
4. ROOT CAUSE - Why it happened
5. RESPONSE - Actions taken
6. LESSONS LEARNED - What we learned
7. PREVENTION - How to prevent recurrence
