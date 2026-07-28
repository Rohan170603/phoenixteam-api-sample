> **WRITING SAMPLE** — Prepared for PhoenixTeam, Technical Writer role
> *Not an official PhoenixTeam document.*

# Phoenix Burst
### User Guide (Sample)

## A note before you read this

I built this as an unsolicited work sample rather than a resume line about "technical writing experience." It's a mock user guide for Phoenix Burst, written the way I'd document it for a real customer onboarding — covering **Burst for Compliance** and **Burst for Software Development**, since those are the two workflows described on your site.

Everything here is invented from public information (your website copy, product descriptions, and testimonials) — I have no access to your actual product, screens, or terminology, so some details are reasonable approximations rather than fact. The goal isn't to get the product specifics perfect; it's to show how I'd structure documentation for an AI-native workflow tool serving compliance and mortgage-technology audiences: plain language, scannable steps, and a tone that matches people who have to *trust* the output, not just use it.

A few things I tried to demonstrate on purpose:

- Writing for a dual audience — a compliance analyst who is not technical, and an engineering lead who is.
- Structuring "how it works" content so it builds trust in an AI system's output, which matters a lot for regulated, human-in-the-loop tools like this one.
- Using consistent formatting patterns (step tables, callouts, FAQs) that would scale across a real documentation set without a rewrite each time.
- Keeping the voice aligned with what I read in your DNA statement — direct, outcome-focused, no filler.

Happy to walk through any of it, or to do the same exercise against a real feature if that's useful.

---

# Phoenix Burst User Guide

Phoenix Burst is PhoenixTeam's GenAI-native platform for mortgage business process fulfillment. Rather than routing work through a checklist, Burst reads source documents, does the analytical work, and hands a human reviewer a finished draft to confirm — cutting the time between "a regulation changed" and "our systems reflect it."

This guide covers the two core workflows: Burst for Compliance and Burst for Software Development. Each section includes what the workflow does, who typically owns it, and a step-by-step walkthrough.

> **WHO THIS GUIDE IS FOR**
> Compliance analysts, product managers, and engineering leads working inside a Burst-enabled organization. No AI or prompting background required — Burst runs the model; you review and direct the output.

## Getting Started

**1. Sign in**
Go to your organization's Burst workspace and sign in with your company credentials. If your organization uses single sign-on, Burst will redirect you automatically — there's no separate Burst password to manage.

**2. Confirm your workspace**
Each workspace is scoped to one organization's documents and history, so nothing you review or generate is visible outside your company's environment. Your workspace name appears in the top-left corner — check it before uploading anything, particularly if you support multiple clients.

**3. Choose a workflow**
From the workspace home, choose Compliance or Software Development depending on the task in front of you. You can switch between them at any time; they draw on the same document library.

---

# Burst for Compliance

Use this workflow when a regulatory or investor guideline document has changed and you need to know what it means for your existing policies and procedures.

Burst reads the source document, identifies what changed against the version on file, and produces a set of discrete change statements — short, unambiguous descriptions of what must be updated, and where. Each statement is written so it can be assigned and tracked independently; nothing is bundled into a single monolithic "read this whole doc" task.

## Walkthrough: Processing a Regulatory Update

| Step | Action | What Happens |
|---|---|---|
| 1 | Upload the updated regulation, investor guide, or bulletin (PDF or Word). | Burst confirms receipt and begins comparing it against the prior version on file for that source. |
| 2 | Review the comparison summary. | Burst shows a plain-language summary of what changed — new requirements, removed requirements, and effective dates — before generating anything downstream. |
| 3 | Generate change statements. | Burst produces a numbered list of change statements, each scoped to a single actionable update, with the source clause referenced. |
| 4 | Assign each statement. | You assign statements to an owner and due date directly in Burst; nothing is exported to a separate tracker unless you choose to. |
| 5 | Mark statements complete as work finishes. | Burst maintains an audit trail of every statement's status, owner, and completion date for compliance reporting. |

> **WHY THE AUDIT TRAIL MATTERS**
> Every change statement keeps a link back to the source clause that triggered it. If an examiner or auditor asks "why did this policy change on this date," the answer is one click away — you're not reconstructing it from memory or email threads.

## Frequently Asked Questions

**Does Burst make the compliance decision for us?**
No. Burst identifies what changed and drafts the change statement; a qualified reviewer on your team confirms it before it's assigned as work. Burst is built human-in-the-loop by design — it accelerates the read-and-triage step, not the judgment call.

**What happens if Burst misses something in a document?**
Flag it directly on the comparison summary using the "Report a gap" control. This both corrects your current review and improves how Burst reads that document type going forward.

**Can we see the original source language behind a change statement?**
Yes — every change statement links back to the exact clause in the source document it was generated from.

---

# Burst for Software Development

Use this workflow when you have a business requirements document (BRD) or an approved change statement from the Compliance workflow and need it translated into engineering-ready work.

Burst generates a complete set of user stories, acceptance criteria, and test cases from the source document — output structured the way your engineering team already plans sprints, not a generic summary that still needs to be rewritten by a business analyst.

## Walkthrough: Turning a BRD into Sprint-Ready Work

| Step | Action | What Happens |
|---|---|---|
| 1 | Upload the BRD, or select an approved change statement from the Compliance workflow. | Burst parses the source for distinct functional requirements. |
| 2 | Review the requirement breakdown. | Burst lists each requirement it identified as a separate line item, so you can confirm nothing was merged or split incorrectly before generating stories. |
| 3 | Generate user stories. | Burst drafts a user story for each requirement, written in standard "as a / I want / so that" format, with acceptance criteria attached. |
| 4 | Generate test cases. | For each story, Burst drafts test cases covering the stated acceptance criteria, including edge cases implied by the source language. |
| 5 | Export or sync. | Send the finished set to your existing backlog tool, or keep it in Burst and update status there as sprints progress. |

> **A NOTE ON SCOPE**
> Burst drafts to the requirement as written. If the source BRD is vague on a point, the generated story will flag that ambiguity rather than silently guessing — you'll see a "BURST: NEEDS CLARIFICATION" note attached to the relevant criterion instead of a confident but unsupported detail.

## Frequently Asked Questions

**Will Burst's user stories match our team's existing format and voice?**
Burst is configured per workspace to match your team's story format, terminology, and sizing conventions. If output doesn't match your conventions, your workspace administrator can adjust the template Burst drafts against.

**Does Burst estimate story points or sprint capacity?**
No. Burst drafts the story and test case content; your team retains estimation and prioritization, since those decisions depend on team velocity and context Burst doesn't have visibility into.

**Can Burst work directly from a Compliance change statement instead of a separate BRD?**
Yes — this is the most common path for regulatory-driven engineering work. Selecting a change statement carries its source context forward, so the generated stories reference the same regulatory clause the change statement did.

---

# Getting Help

If something in Burst doesn't look right, don't route around it silently — flag it. Every generated item (a change statement, a user story, a test case) has a "Report an issue" control that routes to both your workspace administrator and the Burst team, since a pattern worth fixing for you is usually worth fixing for every workspace.

## Support Channels

- **In-app:** the "Report an issue" control on any generated item
- **Workspace administrator:** for access, template, or configuration questions
- **PhoenixTeam support:** for anything outside your administrator's control

---

*End of sample. Prepared as an unsolicited work sample — not an official PhoenixTeam document.*
