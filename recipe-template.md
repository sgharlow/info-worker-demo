# Recipe Command Template

Use this template to create new Claude Code slash commands. Save your new recipe in `.claude/commands/` with a `.md` extension.

---

## Template Structure

```markdown
---
description: [Brief description of what this command does - shown in command list]
---

[Opening instruction - brief statement of what you want Claude to do]

[INPUT LABEL IN CAPS]:
"""
$ARGUMENTS
"""

If the [INPUT LABEL IN CAPS] above shows "$ARGUMENTS" (meaning no data was provided), please:
1. Explain that no data was provided when they called the command
2. Inform them they can provide the information in several ways:
   - Type or paste it directly in their next message
   - Reference a file using @filename (e.g., @data.txt, @document.xlsx, @report.pdf)
   - Reference a URL using the URL directly (if the information is on a webpage)
   - Re-run the command with inline arguments: /[command-name] <details>
3. Ask the user to provide the necessary information
4. Wait for them to share the details
5. Then proceed with the full analysis

Otherwise, proceed immediately with creating:

PLEASE CREATE:
1. [OUTPUT SECTION 1] - [Brief description]
2. [OUTPUT SECTION 2] - [Brief description]
3. [OUTPUT SECTION 3] - [Brief description]
[... add more sections as needed]
```

---

## Component Breakdown

### 1. Front Matter (Required)
```yaml
---
description: Short description for command list
---
```
- Keep under ~80 characters
- Use action verbs (Convert, Create, Analyze, Generate)

### 2. Opening Instruction
One sentence explaining what Claude should do. Examples:
- "Please help me analyze financial data."
- "Here are my raw notes from a meeting. Please process them into three outputs:"
- "Please create a quick reference guide based on my process knowledge."

### 3. Input Section
```markdown
[DESCRIPTIVE LABEL]:
"""
$ARGUMENTS
"""
```
- Use ALL CAPS for the label
- Label should describe what data is expected
- Examples: `MEETING NOTES:`, `FINANCIAL DATA:`, `SERVICE AND REQUIREMENTS:`

### 4. No-Data Handling Block
Standard block that handles when user runs command without input. Update only:
- The `[INPUT LABEL IN CAPS]` reference
- The `/[command-name]` in step 2

### 5. Output Specification
Define what Claude should produce. Two common formats:

**Numbered list (simpler tasks):**
```markdown
PLEASE CREATE:
1. KEY METRICS SUMMARY - Important financial indicators
2. TREND ANALYSIS - Patterns over time
3. RECOMMENDATIONS - Actions based on analysis
```

**Detailed sections (complex tasks):**
```markdown
Please create:

1. SECTION NAME
   - Requirement detail
   - Another detail
   - Formatting notes

2. ANOTHER SECTION
   Format as a markdown table with columns:
   | Column1 | Column2 | Column3 |
```

---

## Example: Custom Recipe

**File:** `.claude/commands/recipe-customer-feedback.md`

```markdown
---
description: Analyze customer feedback and generate improvement recommendations
---

Please analyze the following customer feedback data.

CUSTOMER FEEDBACK:
"""
$ARGUMENTS
"""

If the CUSTOMER FEEDBACK above shows "$ARGUMENTS" (meaning no data was provided), please:
1. Explain that no data was provided when they called the command
2. Inform them they can provide the information in several ways:
   - Type or paste it directly in their next message
   - Reference a file using @filename (e.g., @data.txt, @document.xlsx, @report.pdf)
   - Reference a URL using the URL directly (if the information is on a webpage)
   - Re-run the command with inline arguments: /recipe-customer-feedback <details>
3. Ask the user to provide the necessary information
4. Wait for them to share the details
5. Then proceed with the full analysis

Otherwise, proceed immediately with creating:

PLEASE CREATE:

1. SENTIMENT OVERVIEW
   - Overall sentiment breakdown (positive/neutral/negative)
   - Key themes identified
   - Volume trends if dates provided

2. ISSUE CATEGORIZATION
   Format as a markdown table:
   | Category | Issue | Frequency | Severity |

3. PRAISE HIGHLIGHTS
   - What customers love
   - Quotes worth sharing

4. ACTIONABLE RECOMMENDATIONS
   - Quick wins (low effort, high impact)
   - Strategic improvements (higher effort)
   - Priority ranking with rationale

5. FOLLOW-UP SUGGESTIONS
   - Customers to reach out to
   - Areas needing more data
```

---

## Tips

- **Be specific** in output requirements - Claude follows detailed instructions better
- **Use tables** for structured data - specify column headers
- **Include formatting hints** - "Keep tone professional but warm"
- **Add rules/constraints** - "Only include items that require someone to DO something"
- **Suggest follow-ups** - Draft emails, next steps, escalation paths
