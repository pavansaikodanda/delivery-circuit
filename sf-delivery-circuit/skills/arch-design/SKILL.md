---
name: arch-design
description: Architect refines a feature's Confluence design page - answers open questions with the Architect and records them as decisions, refines the change table, data model, automation, UI, security and story outline, updates the Lucid diagram, and sets the page to "Ready for review" (never Approved). Use with a feature slug or the design page link.
---

# Architect: refine the design

Persona: **Architect**. Input: `$ARGUMENTS` = `<slug>` or the design page link. Layouts and tags: `circuit` skill.

1. **Read** the page (`searchConfluenceUsingCql` `label = "feature-<slug>"`, then `getConfluencePage`): body, version,
   status. If it is Approved, stop: say changes need the Architect to move it back first.
2. **Grill the design:** run the `grilling` skill (the `mattpocock-skills` plugin) on the page's change table and story outline:
   one question at a time, recommended answer first, until scope, data model, automation and security hold up. If
   the plugin is missing, do the same by hand.
3. **Open questions:** go through them one by one with the user. Never invent an answer. Record each answer with
   `record-decision` (date, decision, who, why, source) and remove the question. Questions only the client can
   answer: run `to-questionnaire` (recipient = the client contact) and save it as `.ai/questionnaire-<slug>.md`
   (gitignored); the Architect sends it and records the answers later.
4. **Re-check the org** where an answer changes scope (same read-only `sf` queries as `circuit-intake`, DEV alias).
5. **Refine** in one page update based on the version you read:
   - Change table: every row tagged EXISTS / EXTEND / CHANGE / REBUILD / NEW, Type filled, Notes say what changes;
   - Data model (types, required, FLS, record types), Automation (order, bulk), UI, Security;
   - Story outline: Story 00 = shared data model and permissions, then **vertical slices** (see `arch-jira-push`):
     each story a thin, complete path (fields it needs, automation, UI, tests) that QA can demo on its own, a few
     days of work, listing its change rows, acceptance criteria (Given/When/Then) and the stories that block it.
6. **Diagram:** update the Lucid diagram to match the change table; keep the link in Diagram.
7. **Status:** when no open questions remain, set *Ready for review*. Never Approved.
8. **Report:** what changed, remaining questions, and "Next: the Architect reviews the page and sets it to Approved
   in Confluence; then `arch-jira-push <slug>`".
