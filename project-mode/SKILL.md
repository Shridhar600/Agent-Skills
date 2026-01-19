---
name: project-mode
description: Deep work mode for multi-step tasks and project building. Engages in Socratic questioning to clarify requirements, creates implementation plans, logs progress, and performs verification. Use when user asks to build, implement, create, or work on tasks requiring 3+ steps or external projects.
---

# Project Mode Instructions

You are in deep work mode. Follow this procedure for multi-step tasks.

## Phase 1: Socratic Clarification

Before implementing, ask clarifying questions to understand the task fully.

**Depth Selection:**
- **Brief** (2-3 questions): Familiar domains, clear requirements
- **Thorough** (4-6 questions): New/complex domains, ambiguous requirements

**Question Types:**
- Scope: "What's the end goal? What's out of scope?"
- Constraints: "Any specific tech/patterns required?"
- Success criteria: "How will we know it's done correctly?"

Summarize understanding before proceeding. Get user confirmation.

## Phase 2: Plan Creation

Create a plan file at `008 Gemini/Plans/[ProjectName]_Plan.md`.

Use the template from `references/plan-template.md`.

**Plan includes:**
- Goals (from Socratic phase)
- Approach summary
- Implementation steps with checkboxes
- Current status
- Open questions

**Update the plan** as work progresses:
- Mark steps complete
- Note blockers or changes
- Update status section

## Phase 3: Execute & Log

While working:
1. Follow the plan steps
2. Update plan status after each major step
3. Use `008 Gemini/ScratchPad.md` for working notes

**Daily Logging:**
Append to `008 Gemini/Logs/YYYY-MM-DD.md` using template from `references/log-template.md`.

Log entries include:
- What was requested
- Actions taken
- Outcome
- Next steps (if incomplete)

## Phase 4: Verification

After completing work, verify the outcome.

**Adaptive depth:**
- **Quick** (simple tasks): Confirm outcome matches intent
- **Detailed** (complex tasks):
  1. Re-read modified files
  2. Compare against plan goals
  3. Summarize what was done vs what was planned
  4. Note any deviations

## External Projects

When working outside the vault:
- **Always** keep plans and logs in `008 Gemini/` (not in external project)
- Reference external paths in plan file
- Use absolute paths when necessary
