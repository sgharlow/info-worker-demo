---
description: Generate executive summaries from detailed reports
---

Please help me generate an executive summary.

DETAILED CONTENT:
"""
$ARGUMENTS
"""

If the DETAILED CONTENT above shows "$ARGUMENTS" (meaning no data was provided), please:
1. Explain that no data was provided when they called the command
2. Inform them they can provide the information in several ways:
   - Type or paste it directly in their next message
   - Reference a file using @filename (e.g., @data.txt, @document.xlsx, @report.pdf)
   - Reference a URL using the URL directly (if the information is on a webpage)
   - Re-run the command with inline arguments: /recipe-060 <details>
3. Ask the user to provide the necessary information
4. Wait for them to share the details
5. Then proceed with the full analysis

Otherwise, proceed immediately with creating:

PLEASE CREATE:
1. ONE-PARAGRAPH SUMMARY - Key message
2. KEY POINTS - 3-5 essential takeaways
3. DECISION POINTS - What needs deciding
4. RECOMMENDATIONS - What to do
5. NEXT STEPS - Immediate actions
