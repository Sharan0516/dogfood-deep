# dogfood-deep

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) for deep, end-to-end web application testing with an upfront planning phase.

## Attribution

This skill is derived from the **`dogfood` skill** built into [Claude Code](https://claude.ai/code) by Anthropic. The original skill covers systematic page exploration, issue documentation with screenshots and video repro, and a structured report format.

This version (`dogfood-deep`) extends that foundation with:

- **Planning phase (Step 0)** — before any testing, the skill orients itself by navigating the app, drafts scenario blocks, interviews the user on what to test, and produces a written test plan for approval
- **End-to-end scenario testing** — executes realistic user workflows (not just page-by-page clicks), using domain-specific inputs agreed on during planning
- **Smart gap-filling** — if the user can't provide context, the skill infers sensible defaults from the app type and documents its assumptions
- **AI content quality evaluation** — when the app generates content (sequences, leads, recommendations), evaluates it as a domain expert, not just for functional correctness
- **UX improvement tracking** — logs friction and missing features as low-severity issues alongside bugs
- **HTML report generation** — produces a self-contained `report.html` with all screenshots embedded as base64, alongside the standard `report.md`
- **Scope control** — prevents rabbit holes with a 10–15 min cap per deep-dive to ensure all planned blocks get covered

The original `dogfood` skill remains unchanged. This is an additive variant suited for apps where domain context, end-to-end flows, and AI-generated content quality are important to evaluate.

---

## How it works

```
0. Plan       Orient the app → draft scenarios → interview user → confirm test plan
1. Initialize  Copy report template into output dir
2. Authenticate  Sign in if needed (or skip if done in Step 0)
3. Execute    Run each scenario block using the agreed persona and inputs
4. Document   Screenshot + video repro for each issue, written incrementally
5. Wrap up    Generate report.html, close session, summarize findings
```

---

## Usage

In any Claude Code session:

```
/dogfood-deep https://your-app.com
```

Or with overrides:

```
/dogfood-deep https://your-app.com --session my-session Output directory: ~/qa/my-app
```

The skill will:
1. Open the app and orient itself
2. Ask you 2 questions (orientation check + scenario review) — plus up to 4 more if relevant
3. Present a written test plan for your approval
4. Execute, document issues as it goes, and generate the HTML report at the end

---

## File structure

```
dogfood-deep/
  SKILL.md                              ← skill instructions loaded by Claude Code
  README.md                             ← this file
  references/
    issue-taxonomy.md                   ← severity levels, categories, exploration checklist
  templates/
    dogfood-report-template.md          ← copied to output dir as report.md
    generate_report.py                  ← run at wrap-up to produce report.html
```

---

## Output

Each session produces:

```
{output_dir}/
  test-plan.md          ← confirmed test plan from Step 0
  report.md             ← full issue report (markdown)
  report.html           ← self-contained HTML with embedded screenshots
  auth-state.json       ← saved browser auth state
  screenshots/          ← annotated screenshots for each issue step
  videos/               ← webm repro recordings for interactive issues
```

---

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| [Claude Code](https://claude.ai/code) | Any | The CLI that loads and runs skills |
| [Node.js](https://nodejs.org) | 18+ | Required by agent-browser |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | 0.15+ | Headless browser CLI used for all page interaction |
| [Python 3](https://python.org) | 3.8+ | Runs `generate_report.py` at wrap-up (stdlib only, no pip installs needed) |

### Install agent-browser

**Global install (recommended — faster than npx):**
```bash
npm install -g agent-browser
```

**Or use via npx (no install needed):**
```bash
npx agent-browser --version   # verify it works
```

The skill uses `agent-browser` directly when available (faster Rust client). If only `npx` is available it falls back automatically.

### Install Playwright browsers

agent-browser uses Playwright under the hood. On first use, install the browsers:

```bash
npx playwright install chromium
```

---

## Installing

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/Sharan0516/dogfood-deep ~/.claude/skills/dogfood-deep
```

Claude Code picks up skills automatically from `~/.claude/skills/`.

---

## License

MIT. The `issue-taxonomy.md` and `dogfood-report-template.md` files originate from the Claude Code `dogfood` skill © Anthropic and are included here under fair use for educational and interoperability purposes. All modifications and additions are original work.
