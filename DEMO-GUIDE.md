# Claude Code Recipes Demo Guide

## 30-Minute Team Demo for Engineers, PMs, QA, and People Managers

**Duration:** 30 minutes
**Target Audience:** Engineers, Project Managers, QA, People Managers
**Goal:** Demonstrate the transformative productivity potential of Claude Code slash commands

---

## Agenda Overview

### Standard 30-Minute Version (3 Demos)

| Time  | Section                                                 | Duration |
| ----- | ------------------------------------------------------- | -------- |
| 0:00  | Opening & Context                                       | 3 min    |
| 3:00  | Demo #1: Meeting Notes → Action Items (Everyone)        | 7 min    |
| 10:00 | Demo #2: Performance Review Writing (Managers)          | 7 min    |
| 17:00 | Demo #3: PRD/Requirements Documentation (PMs/Engineers) | 7 min    |
| 24:00 | Q&A + Next Steps                                        | 6 min    |

### Extended 45-Minute Version (5 Demos)

| Time  | Section                                                 | Duration |
| ----- | ------------------------------------------------------- | -------- |
| 0:00  | Opening & Context                                       | 3 min    |
| 3:00  | Demo #1: Meeting Notes → Action Items (Everyone)        | 6 min    |
| 9:00  | Demo #2: Performance Review Writing (Managers)          | 6 min    |
| 15:00 | Demo #3: PRD/Requirements Documentation (PMs/Engineers) | 6 min    |
| 21:00 | Demo #4: Incident Root Cause Analysis (Engineers/QA)    | 6 min    |
| 27:00 | Demo #5: Weekly Status Report (Everyone)                | 6 min    |
| 33:00 | Q&A + Next Steps                                        | 7-12 min |

---

## Pre-Demo Checklist

- [ ] Claude Code installed and authenticated
- [ ] Slash commands installed (globally or in demo project)
- [ ] Terminal/CLI open and ready
- [ ] Sample data prepared (see below)
- [ ] Screen share configured with readable font size

---

## Opening & Context (3 minutes)

### Talking Points

> "Today I'm going to show you something that can save each of you 3-5 hours per week - and that's a conservative estimate.
> 
> Claude Code is Anthropic's official CLI tool, and what makes it powerful for knowledge workers is the ability to create reusable 'recipes' - slash commands that turn complex tasks into single-line operations.
> 
> We have 200 recipes covering everything from meeting notes to strategic planning. I'm going to demo three that are relevant to everyone in this room."

### Quick Stats to Mention

- 200 recipes across 20 categories
- Estimated annual time savings: 1,000-2,000 hours per user
- Works with any file type: text, PDFs, spreadsheets, code

---

## Demo #1: Meeting Notes to Action Items

**Recipe:** `/recipe-001`
**Audience Appeal:** Universal - everyone takes meeting notes
**Time Saved:** 30-60 minutes per meeting

### Setup Narrative

> "Let's start with something we all do - turn meeting notes into action items. This usually takes 20-30 minutes of post-meeting cleanup. Watch how fast this becomes."

### Sample Input Data

Copy and paste this into your demo:

```
/recipe-001 Team sync from Dec 5th. Present: Sarah (PM), Mike (eng lead), Lisa (QA), Tom (design).

We discussed the Q1 roadmap. Sarah mentioned we need to finalize the auth feature by Jan 15th deadline - Mike said the backend is 80% done but needs Lisa to write integration tests. Tom showed mockups for the new dashboard, everyone liked direction but Sarah wants to see mobile versions by next week.

Bug discussion: There's a critical login issue affecting 5% of users, Mike will hotfix by Friday. Lisa found 3 regression bugs in staging, needs Mike to review her tickets.

Budget: Sarah got approval for one more contractor, asked Mike to send her the job req draft by Monday.

Tom mentioned he's taking PTO Dec 20-Jan 2, wants design review scheduled before he leaves.

Action items got a bit scattered - Sarah will send calendar invites for design review. Mike owes Lisa a code walkthrough on the auth module. Lisa will document the test plan and share with team by Thursday.

Next meeting pushed to Tuesday due to holiday schedules.
```

### What to Highlight in Output

1. **Meeting Summary** - "Notice it created a concise summary suitable for sharing"
2. **Action Items Table** - "Look at how it extracted owners, items, and inferred deadlines"
3. **Follow-up Emails** - "It even drafted individual emails I can send to each person"

### Key Talking Point

> "That took 10 seconds instead of 30 minutes. And the output is ready to copy-paste into Slack, email, or Jira."

---

## Demo #2: Performance Review Writing

**Recipe:** `/recipe-013`
**Audience Appeal:** People managers
**Time Saved:** 2-3 hours per review

### Setup Narrative

> "For managers in the room - performance review season is coming. Let me show you how to turn your rough notes into a comprehensive, well-structured review."

### Sample Input Data

```
/recipe-013 Employee: Jordan Chen, Senior Software Engineer, 2 years at company

Accomplishments this year:
- Led migration from monolith to microservices, reduced deploy times 60%
- Mentored 2 junior engineers, both promoted
- On-call response time improved 40% after Jordan's runbook overhaul
- Shipped the notification system 2 weeks early
- Gave 3 tech talks at engineering all-hands

Areas for growth:
- Sometimes skips documentation in rush to ship
- Could delegate more instead of taking on too much
- Needs to push back on unrealistic timelines instead of burning out

Goals from last review:
- Lead a major technical initiative (ACHIEVED - microservices migration)
- Improve team knowledge sharing (ACHIEVED - tech talks, mentoring)
- Better work-life balance (PARTIAL - still working long hours)

Current level: Senior Engineer
Potential: Strong candidate for Staff Engineer track
Compensation: Currently at 75th percentile for level

Manager notes: Jordan is one of our highest performers. Team loves working with them. Need to help with boundaries and delegation skills.
```

### What to Highlight in Output

1. **Overall Assessment** - "See how it structured this with a clear rating justification"
2. **Strengths with Evidence** - "It pulled specific examples to back up each strength"
3. **Development Areas** - "Notice the constructive framing - honest but supportive"
4. **Future Goals** - "Ready-to-use goals for the next review cycle"

### Key Talking Point

> "This gives you an 80% complete draft in seconds. You add your personal touches, but the heavy lifting is done."

---

## Demo #3: Requirements Documentation (PRD)

**Recipe:** `/recipe-082`
**Audience Appeal:** PMs, Engineers, QA
**Time Saved:** 4-8 hours per PRD

### Setup Narrative

> "This one is for PMs and engineers - turning feature ideas into proper requirements documentation. QA folks, you'll love this because it includes acceptance criteria."

### Sample Input Data

```
/recipe-082 Feature: User notification preferences system

Context: Users are complaining about too many notifications. We need a way for them to control what they receive.

What we need:
- Users can toggle notifications on/off by category (marketing, product updates, security alerts)
- Option for email digest (daily/weekly) instead of instant notifications
- Security alerts should always be enabled and cannot be turned off
- Mobile push notification controls separate from email
- Admin override capability for company-wide announcements
- Audit log for compliance - track when users change preferences

Technical notes:
- We use SendGrid for email, Firebase for push
- Need to integrate with existing user profile API
- GDPR compliance required - users must be able to export their preferences
- Expected load: 50k users, average 2 preference changes per user per month

Stakeholders: Product (Sarah), Engineering (Mike), Legal (compliance review needed), Marketing (they want to know opt-out rates)

Timeline: Need MVP by Feb 1st for the European market launch

Known constraints:
- Legacy notification system must keep working during transition
- Mobile app update required - coordinate with mobile team
- Cannot change notification frequency for existing drip campaigns
```

### What to Highlight in Output

1. **Business Requirements** - "High-level objectives tied to user problems"
2. **Functional Requirements** - "Specific, testable requirements"
3. **Non-Functional Requirements** - "Performance, security, compliance - often forgotten"
4. **User Stories** - "Ready for your backlog"
5. **Acceptance Criteria** - "QA team - this is your test plan starter"
6. **Traceability Matrix** - "Links everything together"

### Key Talking Point

> "A document like this usually takes a full day. Now you have a comprehensive starting point in seconds. The team can review and refine instead of starting from scratch."

---

## Demo #4: Incident Root Cause Analysis

**Recipe:** `/recipe-045`
**Audience Appeal:** Engineers, QA, Ops, and anyone involved in incident response
**Time Saved:** 3-5 hours per incident report

### Setup Narrative

> "This next one is critical for engineering and ops teams. After an incident, writing the postmortem usually takes hours - gathering timeline, analyzing root cause, documenting lessons learned. Let me show you how to go from raw incident notes to a complete root cause analysis."

### Sample Input Data

Copy and paste this into your demo:

```
/recipe-045 Incident: Payment processing outage Dec 3rd, 2024

What we know:
The payment service went down during peak hours. Customers couldn't complete purchases. It was bad.

Timeline (rough):
- Around 2:15 PM someone on support Slack said payments were failing
- 2:18 PM - customer complaints started flooding in, about 50 tickets in 10 minutes
- 2:20 PM - I checked the dashboard, saw payment gateway timeouts spiking
- 2:25 PM - paged Mike (on-call), he started looking at logs
- 2:30 PM - Mike found SSL cert errors in the logs
- 2:40 PM - confirmed the SSL certificate on payment-service-prod expired at 2:00 PM
- 2:45 PM - Mike renewed the cert and restarted the service
- 2:50 PM - payments started working again
- 3:00 PM - confirmed all systems normal, started working through failed transaction queue

Impact stuff:
- Total outage was about 30-35 minutes
- ~500 transactions failed during the window
- Estimated $50k in revenue at risk (though most customers retried and succeeded)
- Support queue got backed up, took 2 more hours to clear
- Got escalation from VP of Sales because a big customer demo was affected
- No data loss, no security issues

Why this happened:
- The cert was set to expire Dec 3rd - we knew about this!
- There WAS a monitoring alert configured but it was sending to payments-team@company.com which is an old alias nobody checks anymore
- The cert renewal is a manual process, no automation
- The runbook for cert renewal exists but last updated 18 months ago, wrong steps
- The engineer who usually handles this (Alex) is on parental leave, knowledge gap

People involved:
- Mike (on-call engineer) - did the fix
- Sarah (engineering manager) - incident commander
- Lisa (support lead) - customer communications
- Me (PM) - coordinating and taking notes
- James (VP Sales) - escalated the big customer issue

Things we should probably fix:
- Automate cert renewal somehow?
- Fix the alerting email alias
- Update the runbook
- Maybe add cert expiry to our monitoring dashboard
- Some kind of handoff process when people go on leave
```

### What to Highlight in Output

1. **Incident Summary** - "Notice it created a clear, executive-friendly summary of what happened"
2. **Timeline** - "It organized the chaotic notes into a proper chronological sequence with timestamps"
3. **Impact Analysis** - "Quantified business impact - revenue, customers affected, downstream effects"
4. **Root Cause** - "This is the key insight - it identified the chain of failures, not just the technical issue"
5. **Lessons Learned** - "Structured observations about process and knowledge gaps"
6. **Prevention Plan** - "Actionable recommendations, not just 'do better next time'"

### Key Talking Point

> "Writing a proper incident postmortem usually takes 3-4 hours of gathering info, writing, and editing. This gives you a comprehensive first draft from your raw notes. Your team can focus on discussing solutions instead of writing documentation."

### Why This Demo Works

- **Engineers relate immediately** - everyone has written postmortems
- **Shows value of structure** - messy notes become professional documentation
- **Demonstrates reasoning** - Claude doesn't just format, it identifies root causes
- **Cross-functional appeal** - managers see the business impact section, QA sees prevention items

---

## Demo #5: Weekly Status Report

**Recipe:** `/recipe-002`
**Audience Appeal:** Universal - everyone writes status updates
**Time Saved:** 2-3 hours per week

### Setup Narrative

> "Let's end with something everyone does every week - the status report. You know the drill: Friday afternoon, you're trying to remember everything you did, digging through Slack, Jira, emails... Let me show you how to turn your scattered notes into a polished status report."

### Sample Input Data

Copy and paste this into your demo:

```
/recipe-002 My week Dec 2-6, need to send this to my manager and the broader team

Monday:
- standup, sprint planning took forever (3 hrs)
- finally got the auth backend PR merged after 2 rounds of review
- helped Lisa debug that weird caching issue, turned out to be a race condition

Tuesday:
- worked on integration tests for auth module
- had 1:1 with Sarah, talked about Q1 goals
- dashboard redesign review with Tom - approved his mockups, gave some feedback on mobile nav

Wednesday:
- more integration tests, this is taking longer than expected, about 60% done
- fixed the critical login bug affecting EU users, had to hotfix and deploy same-day
- onboarded Alex (new contractor), showed him around the codebase, set up his dev environment

Thursday:
- integration tests continued
- got blocked on GDPR consent flow - need legal review before I can proceed, sent email to legal@
- team retro, we decided to try new estimation process next sprint
- also still waiting on API credentials from the vendor, pinged them again

Friday (today):
- finished documenting the auth module for Alex
- started looking at performance optimization tickets for next sprint
- this status report :)

Other stuff:
- Jan 15 deadline for auth feature is getting tight - if legal takes more than a week we might slip
- Alex is ramping slower than expected, he's good but the codebase is complex
- Tom is out Dec 20 - Jan 2, need to schedule design review before he leaves
- Mike mentioned we should think about tech debt sprint in Q1

Numbers:
- Closed 12 Jira tickets
- 3 PRs merged
- 1 hotfix deployed
- 0 incidents caused by my changes (knock on wood)
```

### What to Highlight in Output

1. **Highlights Section** - "It extracted the most impactful accomplishments - not just tasks, but value delivered"
2. **Progress Update** - "Organized by workstream, with clear status indicators and percentages"
3. **Blockers & Risks** - "Notice the severity ratings - this helps managers prioritize their support"
4. **Upcoming Section** - "Clear priorities and dependencies for next week"
5. **Professional Formatting** - "Scannable, under one page, ready to send"

### Key Talking Point

> "Friday afternoon, you're tired, you just want to go home. Instead of spending 30-45 minutes crafting your status report, paste your notes and get a polished report in seconds. Your manager gets better information, and you get your Friday back."

### Why This Demo Works

- **Universal relatability** - literally everyone in the room writes status updates
- **Immediate applicability** - they can use this TODAY
- **Shows transformation** - messy brain dump becomes executive-ready communication
- **Low barrier to entry** - no sensitive data concerns, easy first recipe to try

---

## Additional Backup Demos (If Time Permits)

### Option A: Job Description Writing

**Recipe:** `/recipe-061`
**Great for:** Hiring managers, HR

```
/recipe-061 Need to hire a senior backend engineer for my team

Team context:
- E-commerce platform, 50k daily active users
- Python/Django backend, PostgreSQL, Redis, AWS
- Team of 6 engineers, looking to grow to 8
- Hybrid work, 2 days in office (NYC)

What they'll do:
- Own the checkout and payments infrastructure
- Lead technical design for new features
- Mentor junior engineers
- On-call rotation (1 week per month)

Must have:
- 5+ years backend experience
- Strong Python
- Experience with payment systems or fintech
- Good communicator, can work with product and design

Nice to have:
- Django experience
- AWS certifications
- Prior tech lead experience
- Open source contributions

Comp range: $180-220k base + equity
Reports to: me (Engineering Manager)
```

### Option B: Sprint Retrospective Summary

**Recipe:** `/recipe-088`
**Great for:** Scrum masters, engineering leads

```
/recipe-088 Sprint 23 retro notes - Q4 planning sprint

What went well:
- Shipped auth feature on time despite scope creep
- New estimation process worked better
- Cross-team collaboration with design was smooth
- Zero production incidents

What didn't go well:
- Sprint planning took 3 hours (too long)
- Too many meetings mid-sprint interrupted flow
- Documentation debt is piling up
- Dependency on legal team caused delays

What to try:
- Timebox sprint planning to 90 min
- Implement "no meeting Wednesday"
- Add documentation task to every feature ticket
- Create legal review template to speed up process

Team feedback:
- Mike: "We need dedicated time for tech debt"
- Lisa: "Testing environments are flaky, wasting time"
- Tom: "Design handoff process is working great now"
- Sarah: "Let's celebrate wins more"
```

---

## Q&A Preparation

### Anticipated Questions

**Q: How do we install these?**

> "There's a simple copy command - I'll share the install guide after. Takes 2 minutes."

**Q: Can we customize the recipes?**

> "Yes! They're just markdown files. Edit them to match your team's style, add your templates."

**Q: What about sensitive data?**

> "Same considerations as any Claude usage. Don't paste confidential data you wouldn't put in ChatGPT. For internal tools, check with your security team about enterprise options."

**Q: Does this work with files?**

> "Yes! You can reference files with @filename syntax - PDFs, spreadsheets, code files."

**Q: What other recipes are there?**

> "200 total - covering strategic planning, financial analysis, job descriptions, sales prep, incident reports, and more. I'll share the full catalog."

---

## Closing & Next Steps (2 minutes)

### Call to Action

> "Here's what you can do right now:
> 
> 1. **Install Claude Code** - 5 minutes, one command
> 2. **Copy the recipes** - 2 minutes
> 3. **Try one recipe this week** - Start with meeting notes or status reports
> 
> I'll send everyone the install guide and the full recipe catalog after this meeting."

### Resources to Share

- `GETTING-STARTED.md` - Installation guide
- `RECIPES.md` - Full 200-recipe catalog
- `premium-bundle/cheat-sheets/quick-start-by-role.md` - Role-based recommendations

---

## Technical Notes for Demo

### Commands to Have Ready

```bash
# Show available recipes
ls ~/.claude/commands/

# Run a recipe
claude
/recipe-001 [paste content]
```

### Fallback Plan

If live demo fails, have screenshots ready of example outputs from each recipe.

### Screen Settings

- Terminal font: 16pt minimum
- Dark theme works well for visibility
- Have input data in separate notepad for easy paste

---

## Demo Flow Summary

### 30-Minute Version (3 Demos)

```
┌─────────────────────────────────────────────────────────────┐
│  0:00  OPEN: "Save 3-5 hours per week"                      │
├─────────────────────────────────────────────────────────────┤
│  3:00  DEMO 1: Meeting Notes → Action Items                 │
│        • Paste messy notes                                  │
│        • Show structured output                             │
│        • "10 seconds vs 30 minutes"                         │
├─────────────────────────────────────────────────────────────┤
│ 10:00  DEMO 2: Performance Review                           │
│        • Paste review notes                                 │
│        • Show comprehensive review                          │
│        • "80% complete draft instantly"                     │
├─────────────────────────────────────────────────────────────┤
│ 17:00  DEMO 3: PRD/Requirements                             │
│        • Paste feature idea                                 │
│        • Show full documentation                            │
│        • "Full day of work → seconds"                       │
├─────────────────────────────────────────────────────────────┤
│ 24:00  Q&A + Next Steps                                     │
│        • Answer questions                                   │
│        • Share install guide                                │
│        • "Try one recipe this week"                         │
└─────────────────────────────────────────────────────────────┘
```

### 45-Minute Version (5 Demos)

```
┌─────────────────────────────────────────────────────────────┐
│  0:00  OPEN: "Save 3-5 hours per week"                      │
├─────────────────────────────────────────────────────────────┤
│  3:00  DEMO 1: Meeting Notes → Action Items                 │
│        • Paste messy meeting notes                          │
│        • Show summary, action table, follow-up emails       │
│        • "10 seconds vs 30 minutes"                         │
├─────────────────────────────────────────────────────────────┤
│  9:00  DEMO 2: Performance Review                           │
│        • Paste rough employee notes                         │
│        • Show comprehensive review with goals               │
│        • "80% complete draft instantly"                     │
├─────────────────────────────────────────────────────────────┤
│ 15:00  DEMO 3: PRD/Requirements                             │
│        • Paste feature idea                                 │
│        • Show full PRD with user stories + acceptance       │
│        • "Full day of work → seconds"                       │
├─────────────────────────────────────────────────────────────┤
│ 21:00  DEMO 4: Incident Root Cause Analysis                 │
│        • Paste chaotic incident notes                       │
│        • Show structured postmortem                         │
│        • "3-4 hours of documentation → instant"             │
├─────────────────────────────────────────────────────────────┤
│ 27:00  DEMO 5: Weekly Status Report                         │
│        • Paste scattered week notes                         │
│        • Show polished executive-ready report               │
│        • "Get your Friday afternoon back"                   │
├─────────────────────────────────────────────────────────────┤
│ 33:00  Q&A + Next Steps                                     │
│        • Answer questions                                   │
│        • Share install guide                                │
│        • "Try one recipe this week"                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Quick Reference: All 5 Demo Commands

| #   | Recipe             | Command       | Time Saved         | Best For           |
| --- | ------------------ | ------------- | ------------------ | ------------------ |
| 1   | Meeting Notes      | `/recipe-001` | 30-60 min/meeting  | Everyone           |
| 2   | Performance Review | `/recipe-013` | 2-3 hours/review   | Managers           |
| 3   | Requirements/PRD   | `/recipe-082` | 4-8 hours/PRD      | PMs, Engineers, QA |
| 4   | Incident Analysis  | `/recipe-045` | 3-5 hours/incident | Engineers, QA, Ops |
| 5   | Weekly Status      | `/recipe-002` | 2-3 hours/week     | Everyone           |

---

*Demo guide created for premium-claude-code-recipes v2.0*
