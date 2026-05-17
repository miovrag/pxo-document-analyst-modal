# PXO Workflow Analysis — Configure Document Analyst Modal

**Date:** 2026-05-17
**Product:** CustomGPT — Configure Document Analyst modal
**Analyst:** PXO Workflow Analyzer

---

## Step 00 — Problem Hypothesis

**Refined Problem Statement**
The "Configure Document Analyst" modal asks users to choose a document source strategy for their AI agent — but the three options (User uploads + KB, KB only, User uploads only) differ in capability, control, and end-user experience in ways that are non-trivial. A user making the wrong choice silently degrades their agent's usefulness without knowing it.

**Impacted User Segment**
CustomGPT workspace owners and agent builders — typically SaaS founders, ops leads, or product managers — who are setting up a Document Analyst agent for the first time or reconfiguring it after observing unexpected behavior.

**Business Risk**
Misconfigured document source → agent gives poor responses → user blames the AI, not the config → churn or downgrade. Also: users who never expand "Advanced options" miss controls that could significantly improve agent quality.

**Metric at Risk**
- Agent activation rate (% of configured agents that receive their first successful query)
- Configuration completion rate (modal opened → Save Changes clicked without Cancel/close)
- Agent satisfaction (CSAT or thumbs-up rate on Document Analyst responses)

**Current User Alternatives**
Trial-and-error (configure, test, reconfigure), reading documentation externally, or defaulting to whatever is pre-selected without understanding implications.

**Why Now**
The Document Analyst is a named agent visible on the workspace dashboard. As agent orchestration becomes the core product narrative (V3), configuration friction at this step directly gates activation of the highest-intent users.

**Validated Hypothesis**
If we reduce cognitive load in the document source selection step for workspace owners setting up Document Analyst, then configuration completion rate and first-query success will improve, because users currently can't predict the behavioral difference between options without already knowing how the agent works.

**Risk Level: Medium** — The decision is reversible (user can reconfigure), but the cost of a wrong choice is invisible until queries fail, which may happen days after setup.

---

## Step 01 — Empathy Engine

**Think**
- "Is 'User uploads + knowledge base' always better, or is there a reason I'd pick one of the others?"
- "What exactly is my 'knowledge base' in this context — did I set one up already?"
- "If I pick 'Knowledge base only', will my users be confused that they can't upload?"
- "What are 'advanced options'? Are they important? Should I look before saving?"

**Feel**
- Mild anxiety: choosing wrong feels like a trap with no visible safety net
- Curiosity about advanced options, mixed with reluctance to click something that might expand complexity
- Relief at seeing a pre-selected default (User uploads + KB), but uncertainty about whether it's the *right* default *for them*
- Slight distrust: "Reset to default" implies the default is meaningful, but what is it?

**Say**
- "Why would I ever NOT want both?" (misunderstanding the tradeoff)
- "What happens to files my users already uploaded if I switch modes?"
- "I don't know what my knowledge base contains right now."
- "Is this reversible after I save?"

**Do**
- Read all three card descriptions carefully, then re-read the first one
- Hover/click "Show advanced options" out of curiosity, then feel overwhelmed and close it
- Click "Save Changes" on the pre-selected option without fully understanding the other two
- Or: open a new tab to search documentation before deciding

**Hidden Frictions**
- No signal about what is currently active — is this a first-time config or an edit?
- No preview of how the choice affects the end-user chat experience
- "Knowledge base" is referenced without confirming whether one exists for this agent
- "Advanced options" is hidden behind a disclosure with no preview of what's inside

**Emotional Risks**
- False confidence: user picks the default without reading, agent behaves unexpectedly, user feels deceived
- Analysis paralysis: 3 cards feel like 3 equally valid options with no recommended path

**Trust Barriers**
- "Reset to default" at bottom right implies defaults matter — but the default isn't labeled as such on the card itself
- No undo confirmation after "Save Changes" — feels permanent

---

## Step 02 — JTBD Extraction

**Core Functional Job**
Configure how my Document Analyst agent accesses documents so it gives accurate, relevant answers in production.

**Emotional Job**
Feel confident I've set this up correctly and won't have to debug mysterious failures later.

**Social Job**
Deploy an agent that makes my team or customers trust AI-assisted document analysis — and not embarrass me with "I can't access that file" errors.

**Job Steps (chronological)**
1. Open Configure modal (triggered from agent card on dashboard)
2. Understand the difference between the three source options
3. Assess which option matches my knowledge base state and my users' expected behavior
4. (Optional) Explore advanced options
5. Select the appropriate option
6. Save and close
7. Test the agent to verify behavior matches expectation

**Success Definition**
User selects an option they can explain back in their own words, saves, and the agent behaves exactly as expected on the first test query.

**Failure Definition**
User picks an option without understanding it → agent either ignores user uploads or ignores the KB → user reports "the agent isn't working" → reconfigures after debugging → lost trust in platform reliability.

---

## Step 03 — Constraint Mapping

**Technical Constraints**
- The three modes are mutually exclusive radio-style selections — no hybrid logic beyond what option 1 already covers
- "User uploads + knowledge base" is the broadest mode; switching away may require backend state changes (e.g., disabling file attachment UI in chat)
- "Advanced options" likely includes chunking, file type filters, or retrieval settings — their visibility is intentionally deferred

**Data Constraints**
- The modal doesn't surface whether a knowledge base currently exists for this agent — a user picking "KB only" with an empty KB will get an agent that answers nothing
- No display of how many KB documents are indexed or their last-updated status

**Legal/Compliance**
- "User uploads" opens the agent to receiving arbitrary files — potentially sensitive documents. If there's a data retention or privacy policy difference between upload modes, it should be disclosed here.
- Enterprise accounts may have restrictions on which modes are permitted

**Organizational Constraints**
- Teams with strict data governance may need "KB only" to prevent users from injecting unauthorized documents — this is a real use case that isn't surfaced as a recommendation
- The modal doesn't know if this agent serves internal users vs. external customers

**Edge Cases**
- User selects "KB only" but KB is empty → agent is non-functional
- User selects "User uploads only" but their end-users are on a plan that doesn't support file uploads → silent failure
- User switches from "User uploads + KB" to "User uploads only" mid-deployment — what happens to existing KB retrieval in ongoing sessions?
- "Reset to default" — is the default the pre-selected card (User uploads + KB), or a system default that may differ per account type?

---

## Step 04 — Persona Roles

**Naive — "The First-Timer"**
Just created their first Document Analyst agent, following a setup wizard or tutorial. Has never configured an AI agent before. Will read all three cards once, feel uncertain, and default to the pre-selected option because it sounds like "the most complete." Has no knowledge base set up yet. Will be confused when KB retrieval doesn't work and won't trace the cause back to this config step.

**Medium — "The Operator"**
Runs 2-5 agents on the platform. Has a populated knowledge base and knows roughly how retrieval works. Revisiting this config to restrict document sources after a support complaint. Knows what they want but will pause at "advanced options" wondering if there's something they've been missing. Will save quickly but may miss edge cases around switching modes mid-deployment.

**Expert — "The Architect"**
Manages an agency or SaaS product built on CustomGPT. Opens this modal programmatically or frequently across multiple client workspaces. Needs predictable, fast configuration — will skip reading card descriptions entirely and select based on use-case memory. Will click "Show advanced options" every time. Frustrated by lack of a "save as template" option or API-accessible config.

---

## Step 05 — Behavioral Trigger Design

**Activation Trigger**
User clicks the configure (⋮ menu or settings icon) on the Document Analyst agent card on the dashboard. The modal should appear with the current active selection already highlighted — not always defaulting to option 1 if a different option was previously saved.

**Aha Moment**
The moment the user reads option 1's description and thinks: "Oh — it combines both, that's why it's first." The Aha moment is currently present but fragile — it depends on the user reading carefully. It would be stronger with a visual cue showing the KB + upload flow together (even a small diagram or a "Recommended for most cases" label).

**Competence Moment**
User expands "Advanced options," sees a setting they recognize as solving a problem they've had (e.g., file type filter), configures it, and saves — feeling like a power user who "unlocked" a better config.

**Control Moment**
"Reset to default" exists but is positioned as an escape hatch rather than a confidence signal. The control moment should be: user changes the option, sees a brief inline summary of what will change, then confirms with "Save Changes" — feeling in command of a predictable outcome.

---

## Step 06 — Information Architecture

**IA Tree**
```
Configure Document Analyst (modal root)
├── Document Source Selection (primary decision)
│   ├── User uploads + knowledge base [default]
│   ├── Knowledge base only
│   └── User uploads only
├── Advanced Options (secondary, collapsed)
│   ├── [File type filters — inferred]
│   ├── [Retrieval settings — inferred]
│   └── [Other config — inferred]
└── Actions
    ├── Save Changes [primary]
    ├── Cancel [secondary]
    └── Reset to default [destructive-neutral]
```

**Naive Task Flow**
Open modal → read title + subtitle → read card 1 (pre-selected) → glance at cards 2 and 3 → click "Save Changes" → done. Never sees advanced options.

**Medium Task Flow**
Open modal → see current selection → compare card descriptions → click "Show advanced options" → review 1-2 settings → adjust if needed → "Save Changes."

**Expert Task Flow**
Open modal → immediately check which card is selected → click a different option if needed → click "Show advanced options" → adjust specific sub-setting → "Save Changes" in under 10 seconds.

---

## Step 07 — Failure Mode Design

**Failure Mode 1: KB-only selected with empty knowledge base**
- Scenario: User picks "Knowledge base only," saves, deploys. End-users ask questions, agent returns empty or generic responses.
- System Recovery: On save, detect KB document count. If 0, show inline warning: "Your knowledge base is empty. This agent won't be able to answer questions until you add documents. [Go to Knowledge Base →]"
- Graceful Degradation: If KB becomes empty after initial setup, surface a dashboard warning on the agent card rather than silently failing in chat.

**Failure Mode 2: Mode switch mid-deployment breaks existing sessions**
- Scenario: Operator switches from "User uploads + KB" to "KB only" while users have active chat sessions. Users suddenly can't attach files.
- System Recovery: On mode-downgrade save, show a confirmation: "Switching to Knowledge base only will disable file uploads for all users. Active sessions will be affected. Continue?"
- Graceful Degradation: Display a session-level message to end-users: "File uploads are not enabled for this agent."

**Failure Mode 3: User closes modal without saving after making a selection**
- Scenario: User clicks a card, then clicks X or "Cancel" — loses their change without knowing it wasn't saved.
- System Recovery: On close/cancel with unsaved changes, prompt: "You have unsaved changes. Leave without saving?"
- Graceful Degradation: Restore previous state silently, no data loss.

**Failure Mode 4: "Reset to default" misunderstood as "Reset to last saved"**
- Scenario: User clicks "Reset to default" expecting to undo their current session edits, but actually resets to a system default different from their last save.
- System Recovery: Rename to "Reset to system default" and add a tooltip: "This will restore the original settings for this agent type."

---

## Step 08 — Metric Definition

**Primary Metric**
Configuration completion rate: % of modal opens that result in "Save Changes" click (not Cancel or X-close).

**Secondary Metrics**
1. Option distribution: % of saves per each of the 3 source modes — identifies if users are exploring or always defaulting
2. Advanced options expansion rate: % of modal opens where user expands "Show advanced options" — proxy for engagement depth
3. Post-config query success rate: % of first queries after Document Analyst config that return a substantive (non-error, non-empty) response

**Early Signal (7-day)**
- Modal abandonment rate drops below 25%
- "KB only" saves with empty KB: should trend toward 0 after warning is added
- Advanced options expansion rate > 15% (indicates users engaging beyond surface config)

**Long-Term Signal (30-day)**
- Agent satisfaction score (CSAT / thumbs) for Document Analyst agents configured post-redesign vs. pre-redesign cohort
- Reconfiguration rate: % of Document Analyst agents whose source mode is changed within 14 days of initial config (high rate = users correcting mistakes)

**Leading Indicators**
- Time-to-save: if median drops after redesign, users are more confident
- Support ticket volume mentioning "Document Analyst" or "knowledge base not working"
- "Reset to default" click rate — high rate signals confusion about what they just configured

---

## Step 09 — Low-Fi Specification

**Layout Structure**
```
┌─────────────────────────────────────────────┐
│  Configure Document Analyst           [×]   │
├─────────────────────────────────────────────┤
│  Where can documents come from?             │
│  Choose which sources this agent analyzes.  │
├─────────────────────────────────────────────┤
│  [Card 1 ✓]  [Card 2]  [Card 3]            │
│  (icon + title + description)               │
│  [KB status indicator if KB-dependent]      │
├─────────────────────────────────────────────┤
│  ▼ Show advanced options                    │
├─────────────────────────────────────────────┤
│  [Save Changes]  Cancel       Reset to def  │
└─────────────────────────────────────────────┘
```

**Priority Hierarchy**
1. The three source option cards (primary decision)
2. "Save Changes" CTA
3. Advanced options disclosure
4. Cancel / Reset (escape actions, lowest priority)

**CTA Logic**
- "Save Changes" is always enabled (even if no change was made — prevents confusion)
- "Cancel" dismisses without saving
- "Reset to default" should require a secondary confirm or tooltip — it's a destructive-neutral action that can surprise users

**State Logic**

| State | Behavior |
|---|---|
| Loading | Modal opens with spinner while fetching current config |
| Default (first open) | Card 1 pre-selected, KB status unknown |
| Dirty | User selected a different card — Save Changes pulses or changes label to "Save Changes ●" |
| Saving | Save Changes shows spinner, cards disabled |
| Success | Modal closes, dashboard shows updated config tag on agent card |
| Error | Inline error below CTA: "Failed to save. Try again." |
| KB-empty warning | Inline yellow banner below card 2 when selected |

**Empty States**
- Advanced options expanded but no settings exist: "No advanced options available for this configuration."

**Error States**
- Save fails: "Unable to save changes. Check your connection and try again." with retry button.
- KB empty + KB-only selected: "Your knowledge base has no documents. Add documents before using this mode. [Open Knowledge Base]"

---

## Step 10 — Heuristic & Cognitive Audit

**Visibility of System Status**
- Violation: The modal doesn't show whether this is a first-time configuration or an edit of an existing setting. The pre-selected card (option 1) may not reflect the current active config.
- Improvement: Load and display the currently saved configuration on open. Show a subtle "Currently active" label on the saved option.

**Match Between System and Real World**
- Violation: "Knowledge base" is used without confirming it exists for this agent. Users unfamiliar with the concept get no grounding.
- Improvement: Show KB document count inline: "Your knowledge base — 12 documents" below the card description when KB-dependent options are shown.

**User Control and Freedom**
- Violation: "Reset to default" is positioned with the same visual weight as "Cancel" — easy to click accidentally with no confirmation.
- Improvement: Add a confirmation tooltip or dialog. Rename to "Reset to system default."

**Consistency and Standards**
- Partial violation: The card selection interaction (click to select, no explicit radio button) is non-standard. The purple border indicates selection but there's no checkmark or "Selected" label on the card itself.
- Improvement: Add a checkmark icon in the card's top-right corner when selected.

**Error Prevention**
- Violation: No warning when user selects "KB only" with an empty KB. No unsaved-changes prompt on Cancel/X.
- Improvement: Implement KB-empty detection + unsaved-changes guard (Step 07).

**Recognition Over Recall**
- Violation: "Show advanced options" gives no hint of what's inside. Users can't decide whether to expand without opening.
- Improvement: Show a preview line: "Advanced options: file types, retrieval depth, response format."

**Flexibility and Efficiency of Use**
- Violation: No keyboard navigation between cards. Expert users can't tab-select.
- Improvement: Cards should be focusable and selectable via arrow keys + Enter.

**Aesthetic and Minimalist Design**
- Pass: The modal is clean, three cards are well-spaced, copy is concise. No extraneous elements.

**Cognitive Load**
- The three-card layout requires comparing three options simultaneously. For the Naive user, this is near the limit of working memory.
- Improvement: Add a subtle "Recommended" badge on option 1 to reduce decision effort without removing choice.

**Progressive Disclosure**
- Pass for advanced options. However, the KB-empty edge case (a critical failure path) is not disclosed even when relevant.
- Improvement: Surface contextual warnings inline rather than making users discover failures post-deploy.

**Accessibility (WCAG 2.1)**
- Cards rely entirely on border color for selection state — insufficient for color-blind users.
- "Show advanced options" chevron (▼) may not have sufficient contrast.
- Improvement: Add both a checkmark icon and aria-selected/aria-checked to cards. Ensure 4.5:1 contrast on all text.

---

## Step 11 — High-Fi Execution

**Component Inventory**

| Component | States |
|---|---|
| Modal container | default, loading, saving, error |
| Source option card | default, hover, selected, disabled |
| KB status badge | not-empty (green dot + count), empty (yellow dot + warning), loading |
| "Show advanced options" disclosure | collapsed, expanded, loading-inner |
| Save Changes button | default, hover, loading (spinner), disabled, success-flash |
| Cancel button | default, hover |
| Reset to default | default, hover, confirm-required (tooltip) |
| Unsaved-changes guard | dialog overlay on close/cancel |
| KB-empty warning banner | shown conditionally when KB-only or User+KB selected with empty KB |

**Interaction Details**
- Card selection: single click selects, previous selection deselects. Selected card: purple border (2px), checkmark in top-right corner, background tint (#F5F3FF)
- Hover on unselected card: light border (#C4B5FD), subtle elevation shadow
- "Show advanced options": accordion expand, 200ms ease-in-out. Chevron rotates 180°.
- Save Changes: click triggers loading state (spinner replaces label text, button width locked), 300ms; on success modal closes with a 150ms fade; dashboard agent card briefly flashes "Saved"

**Motion Logic**
- Modal open: fade + scale from 0.96 to 1.0, 180ms ease-out
- Modal close: fade + scale to 0.96, 140ms ease-in
- Card selection transition: border and background color, 120ms ease
- KB-empty warning: slide-down from card bottom, 200ms ease-out
- Advanced options: max-height transition, 200ms ease-in-out

**Microcopy**

| Element | Copy |
|---|---|
| Modal title | Configure Document Analyst |
| Section question | Where can documents come from? |
| Section subtext | Choose which sources this agent can analyze. |
| Card 1 title | User uploads + knowledge base |
| Card 1 body | Users can upload files in chat, and the agent also pulls from your knowledge base. |
| Card 1 badge | Recommended |
| Card 2 title | Knowledge base only |
| Card 2 body | Agent answers from your knowledge base only. Users can't attach files in chat. |
| Card 2 KB-empty warning | Your knowledge base is empty — add documents or this agent won't be able to respond. [Add documents →] |
| Card 3 title | User uploads only |
| Card 3 body | Users upload documents, images, or files in chat for the agent to analyze. |
| Advanced options trigger | Advanced options — file types, retrieval settings |
| Save CTA | Save Changes |
| Cancel | Cancel |
| Reset | Reset to system default |
| Reset tooltip | Restores the original settings for this agent type. |
| Unsaved guard title | Unsaved changes |
| Unsaved guard body | You've made changes that haven't been saved. Leave without saving? |
| Unsaved guard CTA | Leave without saving |
| Unsaved guard cancel | Keep editing |
| Save error | Couldn't save changes. Check your connection and try again. |

**Visual Hierarchy**
1. Modal title (H2, 20px, semibold)
2. Section question (H3, 16px, medium)
3. Section subtext (body, 14px, regular, muted)
4. Card titles (14px, semibold)
5. Card descriptions (13px, regular, muted)
6. Action bar (Save = primary filled, Cancel = ghost, Reset = text)

**Edge Case Rendering**
- Long agent name in title: truncate with ellipsis at 40 chars, show full name in tooltip
- Mobile/narrow viewport: cards stack vertically (1-column), full-width Save button

**Responsive Behavior**
- ≥ 768px: 3-column card grid (current layout)
- < 768px: 1-column stacked cards, modal fills 95vw

---

## Step 12 — Validation Loop

**Before Development**

| Test | Method | Pass Criteria |
|---|---|---|
| Cognitive load test | 5-second test: show modal, ask "Which option would you pick for an internal helpdesk bot with a populated knowledge base?" | ≥ 70% pick option 1 or option 2 and can explain why |
| Job completion speed | Time naive users from modal open to Save Changes | Median < 45 seconds |
| Risk perception | Ask "Can you undo this choice after saving?" | ≥ 80% say yes (confirms reversibility is perceived correctly) |
| KB-empty awareness | Show KB-only card selected + empty KB → ask "What would happen if you saved?" | ≥ 60% anticipate a problem (validates warning is needed) |

**What to prototype first**
1. KB-empty inline warning (highest failure risk, easiest to build)
2. "Recommended" badge on option 1 (highest cognitive load reduction for least effort)
3. Unsaved-changes guard (prevents silent data loss)
4. "Currently active" config indicator on modal open

**After Release**

| Signal | Watch For | Threshold |
|---|---|---|
| Reconfiguration rate | Users switching modes within 14 days | > 20% = users correcting mistakes |
| KB-only + empty KB saves | Count of saves in this state | Should be near 0 post-warning |
| Advanced options expansion | % of modal opens | < 5% = users aren't finding value; > 40% = may need to surface more upfront |
| Support tickets | "Document Analyst not working" / "agent not finding files" | 30% reduction vs. pre-release baseline |
| Time-to-save | Median seconds from open to Save | Target: drop from current baseline by ≥ 20% |

**Unexpected Failure Modes to Monitor**
- Users clicking "Save Changes" immediately without reading any card — may need onboarding tooltip on first open
- "Reset to default" click rate spikes — signals users are confused about what they configured
- Advanced options being expanded then immediately closed — may mean the contents are confusing or irrelevant

**Iteration Triggers**
- Reconfiguration rate > 20% → investigate which mode switch is most common → clarify that card's description
- Support tickets don't drop → audit KB-empty warning visibility → consider blocking confirmation rather than inline banner
- Advanced options expansion < 5% → consider surfacing 1-2 advanced settings inline rather than behind disclosure

---

## Executive Summary

The "Configure Document Analyst" modal is functionally complete but cognitively fragile: it presents three source modes as equal choices without guiding users toward the right one for their context, and it silently allows a critical failure path — KB-only selection with an empty knowledge base — that will manifest as a non-functional agent in production. The most impactful near-term fixes are: (1) a "Recommended" badge on option 1 to reduce decision friction for the majority of users, (2) a KB-empty inline warning triggered when KB-dependent modes are selected, and (3) an unsaved-changes guard on Cancel/X to prevent silent config loss. Longer term, surfacing the current active configuration on modal open and adding a plain-language preview of advanced options will close the gap between what expert users get from this modal and what naive users need. Success is measured by a reconfiguration rate under 20% and a 30%+ reduction in "Document Analyst not working" support tickets within 30 days of release.
