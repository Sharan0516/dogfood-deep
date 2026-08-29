---
name: dogfood-deep
version: "1.0"
description: Deep end-to-end dogfood testing with an upfront planning phase. Use when asked to "dogfood", "QA", "test this app", or "find issues" — and you want scenario-based testing (not just surface exploration). Starts by orienting the app, interviewing the user on what to test, building a test plan, then executing realistic end-to-end workflows. Produces a structured report with full reproduction evidence for every finding.
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
---

# Dogfood Deep

Deep end-to-end dogfood testing with a planning phase. Orient the app, agree on scenarios with the user, then execute like a real user — not a robot clicking every button.

## Setup

Only the **Target URL** is required. Everything else has sensible defaults — use them unless the user explicitly provides an override.

| Parameter | Default | Example override |
|-----------|---------|-----------------|
| **Target URL** | _(required)_ | `vercel.com`, `http://localhost:3000` |
| **Session name** | Slugified domain (e.g., `vercel.com` -> `vercel-com`) | `--session my-session` |
| **Output directory** | `./dogfood-output/` | `Output directory: /tmp/qa` |
| **Scope** | Full app | `Focus on the billing page` |
| **Authentication** | None | `Sign in to user@example.com` |

## Step 0pre: Input Validation

- **Target URL required:** If no URL is provided, ask for one before proceeding. Do not default to a URL.
- **URL accessibility:** During Phase A orientation, if the page returns a connection error or blank screen, stop planning and report the issue immediately.

---

## Error Handling

| Failure | Response |
|---------|----------|
| Test plan generation blocked (app too complex to orient, login wall with no credentials) | Save the partial orientation screenshots, report what was observed, and ask user for guidance |
| Browser crashes mid-test block | Save the report with all issues documented so far (incremental writes), note which BLOCK was interrupted, and offer to resume from that block |
| Recording/screenshot failure during repro | Continue documenting the issue in text with repro steps, mark evidence as "capture failed" in the report |
| Slow app causes repeated timeouts | Add extra `wait` time, note the performance issue in the report, and adjust pacing for remaining blocks |

---

Always run **Step 0 -- Plan** first before any testing begins. Skip it only if the user explicitly says "skip planning" or "just explore".

Always use `agent-browser` directly — never `npx agent-browser`. The direct binary uses the fast Rust client.

## Workflow

```
0. Plan          Orient the app, interview the user, build and confirm test plan
1. Initialize    Set up session, output dirs, report file
2. Authenticate  Sign in if needed, save state
3. Execute       Run each scenario block from the test plan
4. Document      Screenshot + record each issue as found (inline with step 3)
5. Wrap up       Update summary counts, close session
```

---

### 0. Plan

This step happens before any output directories are created or any testing begins. The goal is to understand the app, agree on what to test, and get the user's sign-off on a test plan.

#### Phase A — Initialize and orient (look, don't test)

Create output directories, open the app, handle any login wall, then navigate through each top-level section. **Do not test anything yet.** Just map the structure.

```bash
mkdir -p {OUTPUT_DIR}/screenshots {OUTPUT_DIR}/videos
agent-browser --session {SESSION} open {TARGET_URL}
agent-browser --session {SESSION} wait --load networkidle
agent-browser --session {SESSION} snapshot -i
```

**Authentication check:** If the snapshot shows a login screen, authenticate now before continuing:

```bash
# Fill credentials using refs from the snapshot
agent-browser --session {SESSION} fill @e1 "{EMAIL}"
agent-browser --session {SESSION} fill @e2 "{PASSWORD}"
agent-browser --session {SESSION} click @submit
agent-browser --session {SESSION} wait --load networkidle
agent-browser --session {SESSION} state save {OUTPUT_DIR}/auth-state.json
```

For OTP/email codes: ask the user, wait for their response, then enter the code.

Once past the login wall (or if no login was needed), screenshot and navigate each top-level section:

```bash
agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/orient-home.png
# For each top-level nav item:
# agent-browser --session {SESSION} click @nav-item
# agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/orient-{section}.png
```

From this pass, identify and note:
- **App type**: CRM, campaign tool, e-commerce, analytics dashboard, dev tool, etc.
- **Core loop**: The primary workflow a user completes (create → configure → launch, browse → add → checkout, etc.)
- **Major sections**: All top-level nav items and what they contain
- **User personas**: Who the app appears to be for (based on UI labels, empty states, onboarding copy)
- **Side effects**: Does the app send emails, charge cards, post to social, or take other real-world external actions?

#### Phase B — Draft scenario blocks

Based on the orientation, draft 3–6 end-to-end testing scenarios. Each scenario is a realistic user workflow — not just "visit a page", but a complete goal a real user would accomplish:

| App type | Example E2E scenario |
|----------|---------------------|
| Campaign tool | Create campaign → answer AI questions → review leads → launch outreach |
| E-commerce | Search product → add to cart → checkout → order confirmation |
| CRM | Create contact → log activity → move through pipeline stage |
| Analytics | Connect data source → configure chart → share dashboard |
| Auth/team tool | Sign up → configure settings → invite team member → revoke access |

Always include these blocks regardless of app type:
- **Settings / account configuration** — at least one settings section end-to-end
- **Create primary object** — whatever the main entity is (campaign, contact, product, etc.)
- **View + edit + delete existing item** — on something that already exists
- **Edge cases** — empty states, invalid inputs, long strings, special characters
- **Console sweep** — JS errors across all major pages

#### Phase C — Interview the user

Ask targeted questions based on what you observed. Keep it short — not a long form.

**Always ask both of these:**

1. **Orientation check**: Share your 1–2 sentence summary of the app and ask if it's right. "This looks like [summary]. Is that right? Anything important I'm missing?"

2. **Scenario review**: "Here's what I'm planning to test: [numbered list of drafted blocks]. Anything to add, change, or skip?"

**Ask these if relevant (use judgment):**

3. **Real data / side effects**: "Should I create real records and trigger real actions (e.g., actually send emails, submit real forms)? Or keep it read-only where possible?"
   *Default if not asked: create real records in the app, but don't trigger external sends (email, SMS, payments) unless the user explicitly says it's fine.*

4. **Domain context**: For apps with AI-generated content, persona-based flows, or domain-specific search inputs: "What inputs should I use? (e.g., What industry, job title, geography, or use case should I simulate?)"
   *Default if not asked: use a realistic but generic persona matching the app's apparent market (B2B SaaS → mid-market tech buyer, e-commerce → regular consumer, HR tool → HR manager at a 200-person company).*

5. **User roles**: "Are there other user roles or permission levels I should test?"
   *Default if not asked: test with the authenticated account only.*

6. **Focus / skip**: "Any area you want me to go deep on, or anything to skip?"
   *Default if not asked: cover all major sections, spend more time on the core loop.*

**Gap-filling rule:** If the user doesn't answer a question or says "use your judgment" — don't block. Fill in based on app type, document the assumption in the test plan header, and move forward.

#### Phase D — Write and confirm the test plan

Write the test plan in a clear block-based structure and present it to the user before starting execution.

```
## Test Plan: {App Name}
**URL:** {URL}
**Orientation:** {2-3 sentence summary of what the app does and its core loop}
**Real data:** {yes / read-only / yes except external sends}
**Assumptions:** {any gap-fills made when user didn't provide info — e.g., "Using B2B SaaS buyer persona since none was specified"}

### BLOCK 1 — {Core workflow name}
{What the workflow is, specific inputs to use, what to evaluate beyond just functional correctness}

### BLOCK 2 — {Second workflow}
...

### BLOCK N — Edge cases & console sweep
{List of edge inputs, state tests, and pages to check for console errors}
```

Save the test plan to disk before presenting it:

```bash
# Write the confirmed plan to {OUTPUT_DIR}/test-plan.md
```

**Wait for the user to confirm before beginning execution.** A "looks good" or "go ahead" is sufficient. If the user changes a block, update the file and confirm again.

---

### 1. Initialize

Output directories and the browser session are already set up from Step 0. Just copy the report template and fill in the header fields:

```bash
cp {SKILL_DIR}/templates/dogfood-report-template.md {OUTPUT_DIR}/report.md
```

---

### 2. Authenticate

If the app required login during Step 0, authentication is already complete — skip this step.

If credentials weren't available at that point, authenticate now:

```bash
agent-browser --session {SESSION} snapshot -i
# Identify login form refs, fill credentials
agent-browser --session {SESSION} fill @e1 "{EMAIL}"
agent-browser --session {SESSION} fill @e2 "{PASSWORD}"
agent-browser --session {SESSION} click @e3
agent-browser --session {SESSION} wait --load networkidle
agent-browser --session {SESSION} state save {OUTPUT_DIR}/auth-state.json
```

For OTP/email codes: ask the user, wait for their response, then enter the code.

---

### 3. Execute

Before starting: read [references/issue-taxonomy.md](references/issue-taxonomy.md) to calibrate what to look for — severity levels, categories, and the exploration checklist.

Work through each BLOCK from the confirmed test plan in sequence.

**Scope control:** If a block reveals a deep problem worth investigating, spend at most 10–15 minutes digging before documenting what you found and moving on. Document the issue with the evidence available — don't let one rabbit hole prevent covering the other blocks.

For each block:
- **Act as the real user persona** from the test plan — not a generic tester
- **Use the domain inputs** agreed in planning (real company names, realistic search terms, plausible form values)
- **Complete the full workflow end-to-end** before moving to the next block
- **Note divergences from expected outcomes** (e.g., AI generates irrelevant results for the persona specified, a form accepts invalid input, a flow dead-ends)
- **Check the console** at the end of each block before moving on

Generic placeholder data ("test", "foo", "asdf") misses the issues real users encounter. An app tested with domain-specific inputs will surface quality problems — in AI content, in validation logic, in persona-relevant edge cases — that generic inputs never would.

At each major page or state change:

```bash
agent-browser --session {SESSION} snapshot -i
agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/{page-name}.png
agent-browser --session {SESSION} errors
agent-browser --session {SESSION} console
```

---

### 4. Document Issues (Repro-First)

Steps 3 and 4 happen together — explore and document in a single pass. When you find an issue, stop and document it immediately before moving on.

Every issue must be reproducible. Prove it with evidence — don't just note it.

#### Interactive / behavioral issues (functional, ux, console errors on action)

These require interaction to reproduce — use video and step-by-step screenshots:

```bash
agent-browser --session {SESSION} record start {OUTPUT_DIR}/videos/issue-{NNN}-repro.webm
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/issue-{NNN}-step-1.png
sleep 1
# Perform action
sleep 1
agent-browser --session {SESSION} screenshot {OUTPUT_DIR}/screenshots/issue-{NNN}-step-2.png
sleep 2
agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/issue-{NNN}-result.png
agent-browser --session {SESSION} record stop
```

Write numbered repro steps in the report, each referencing its screenshot.

#### Static / visible-on-load issues (typos, misalignment, console errors on load)

Single annotated screenshot, no video:

```bash
agent-browser --session {SESSION} screenshot --annotate {OUTPUT_DIR}/screenshots/issue-{NNN}.png
```

Set **Repro Video** to `N/A`.

---

**For all issues:**

1. **Append to the report immediately.** Never batch issues for later. Write each one as you find it.
2. **Increment the issue counter** (ISSUE-001, ISSUE-002, ...).

---

### 5. Wrap Up

Wrap up when all BLOCKs from the test plan have been covered. Depth of evidence matters more than issue count — 5 well-documented issues beats 15 vague ones.

1. Re-read the report and update the summary severity counts. Every `### ISSUE-` block must be reflected in the totals.

2. Generate the HTML report:

```bash
cp {SKILL_DIR}/templates/generate_report.py {OUTPUT_DIR}/generate_report.py
python3 {OUTPUT_DIR}/generate_report.py
open {OUTPUT_DIR}/report.html 2>/dev/null || xdg-open {OUTPUT_DIR}/report.html
```

This produces a self-contained `report.html` with all screenshots embedded. No external files needed — share or open it in any browser.

3. Close the session:

```bash
agent-browser --session {SESSION} close
```

4. Tell the user both files are ready (`report.md` and `report.html`): total issues, breakdown by severity, most critical items.

---

## Guidance

- **Always plan before testing.** Step 0 is not optional. The quality of end-to-end testing depends entirely on testing realistic scenarios with realistic inputs — and that requires upfront context from the user and from the app itself.

- **Behave like a real user with a real job to do.** Use domain-appropriate inputs — real company names, plausible search terms, realistic form values. Match the persona from the test plan. Generic placeholder data misses the issues real users encounter.

- **End-to-end scenarios surface more issues than page coverage.** A single completed workflow (create → configure → launch → observe result) finds more bugs than clicking every button on every page. Prioritize depth on the core loop over breadth across all pages.

- **When testing AI-generated content, evaluate quality — not just whether it rendered.** Is the output relevant to the persona? Are the suggestions sensible? Would a real user trust this? Note specific weaknesses (e.g., "subject lines are generic and don't reference the persona's industry", "lead titles don't match the ICP").

- **Note UX improvement opportunities, not just bugs.** Friction points, missing guidance, confusing flows, and inconsistent patterns belong in the report even when not technically broken. Use Low severity / UX category for these.

- **Spot-check AI-generated data for accuracy.** If the app generates leads, recommendations, or summaries, verify that the output is accurate and relevant — not just that it rendered without error.

- **Repro is everything.** Every issue needs proof — but match evidence to the issue. Interactive bugs need video and step-by-step screenshots. Static bugs (typos, visual glitches visible on load) only need a single annotated screenshot. Don't record video for static issues.

- **Write findings incrementally.** Append each issue to the report as you discover it. If the session is interrupted, findings are preserved. Never batch all issues for the end.

- **Check the console.** Many issues are invisible in the UI but show up as JS errors or failed network requests.

- **Type like a human.** During video recording, use `type` instead of `fill` — it types character-by-character. Use `fill` only outside video recording when speed matters.

- **Pace repro videos for humans.** Add `sleep 1` between actions and `sleep 2` before the final result screenshot. Videos should be watchable at 1x speed.

- **Be efficient with commands.** Batch independent `agent-browser` commands in a single shell call. Use `agent-browser --session {SESSION} scroll down 300` for scrolling — not `key` or `evaluate`.

- **Never delete output files.** Do not `rm` screenshots, videos, or the report mid-session. Work forward, not backward.

- **Never read the target app's source code.** You are testing as a user. All findings must come from what you observe in the browser.

---

## Memory & Learned Preferences

This skill remembers app-specific context and testing preferences across sessions.

**Memory file:** Check the auto-memory directory for `dogfood-deep.md`:
```bash
cat "$(find ~/.claude/projects -name 'dogfood-deep.md' -path '*/memory/*' 2>/dev/null | head -1)" 2>/dev/null || echo "NOT_FOUND"
```

### Loading preferences (at session start)

Before Step 0 (Plan), check for saved preferences. If found, load and auto-apply:

```
Learned preferences loaded:
├─ Known apps: [e.g. "my-app (localhost:3000) — tested 3 times"]
├─ Recurring issues: [e.g. "console errors on settings page"]
├─ Test preferences: [e.g. "always include accessibility checks"]
└─ Report format: [e.g. "prefers HTML report opened automatically"]
```

For previously tested apps, reference past findings to check for regressions.

### What to save after each run

At the end of every dogfood session, update the memory file with:

- **Apps tested** — URL, app name, date, number of issues found
- **Recurring issues** — issues found across multiple sessions (regression tracking)
- **Testing preferences** — scope preferences, severity focus, areas to always check
- **Auth patterns** — which apps need login, what type (OAuth, email/pass, SSO) — NOT credentials
- **Report preferences** — HTML vs markdown, auto-open behavior, output directory
- **Scenario patterns** — which types of E2E scenarios the user cares most about
- **Known quirks** — app-specific notes (e.g. "slow to load, needs extra wait time")

Use the Edit tool to update existing entries — never duplicate. Save to `~/.claude/projects/-Users-sharan-Projects/memory/dogfood-deep.md`.

### What NOT to save

- Credentials or auth tokens
- Specific bug details (those live in reports)
- Session-specific test plans

---

## References

| Reference | When to Read |
|-----------|--------------|
| [references/issue-taxonomy.md](references/issue-taxonomy.md) | Before executing — calibrate severity levels, categories, and exploration checklist |

## Templates

| Template | Purpose |
|----------|---------|
| [templates/dogfood-report-template.md](templates/dogfood-report-template.md) | Copy into output directory as the report file |
| [templates/generate_report.py](templates/generate_report.py) | Run at wrap-up to generate self-contained HTML from report.md |

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-03-13 | Pre-Flywheel baseline (existing behavior, no standard sections) |
