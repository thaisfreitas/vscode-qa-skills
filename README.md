# vscode-qa-skills

Portable VS Code Copilot customizations for QA engineers. Drop them into any project and get AI-powered QA assistance directly in VS Code — no setup, no extra tooling, just GitHub Copilot.

## What's inside

| File | Type | What it does |
|---|---|---|
| `.github/copilot-instructions.md` | Always-on | Sets global QA standards for all Copilot responses in the project |
| `.github/prompts/bug-ticket.prompt.md` | Slash command | Creates structured bug reports for Jira / Linear / GitHub Issues |
| `.github/prompts/acceptance-criteria.prompt.md` | Slash command | Writes Given/When/Then ACs for user stories |
| `.github/prompts/test-cases.prompt.md` | Slash command | Generates test cases with a traceability matrix |
| `.github/prompts/regression-tests.prompt.md` | Slash command | Creates prioritized regression plans with impact analysis |
| `.github/prompts/test-strategy.prompt.md` | Slash command | Builds a full test strategy document |
| `.github/prompts/exploratory-charter.prompt.md` | Slash command | Creates time-boxed exploratory testing charters |
| `.github/prompts/test-summary-report.prompt.md` | Slash command | Writes test execution reports with go/no-go recommendation |
| `.github/prompts/release-risk-assessment.prompt.md` | Slash command | Scores release risk and produces a go/no-go assessment |
| `.github/instructions/playwright-e2e.instructions.md` | Auto-applied | Enforces Playwright E2E standards on `*.spec.ts` files |
| `.github/instructions/playwright-api.instructions.md` | Auto-applied | Enforces Playwright API standards on `tests/api/**` files |

---

## How to install in any project

### Option 1 — Copy into your project (recommended for teams)

```bash
# Clone this repo
git clone https://github.com/thaisfreitas/vscode-qa-skills.git

# Copy the .github folder into your project root
cp -r vscode-qa-skills/.github /path/to/your-project/
```

Everyone on the team who uses VS Code + GitHub Copilot gets the skills automatically.

### Option 2 — Install globally (for personal use across all projects)

VS Code supports user-level prompt files. Open the Command Palette and run:

```
Chat: New Prompt File → User
```

Or copy the prompts to your VS Code user data folder directly:

```bash
# macOS
cp vscode-qa-skills/.github/prompts/*.prompt.md \
  "$HOME/Library/Application Support/Code/User/prompts/"
```

Prompts stored at user level are available in every workspace, without copying files per project.

### Option 3 — Git submodule (for teams that want to track updates)

```bash
git submodule add https://github.com/thaisfreitas/vscode-qa-skills.git .vscode-qa-skills
cp -r .vscode-qa-skills/.github .
```

---

## How it works

VS Code Copilot has three types of customizations used here:

| Type | File pattern | Behavior |
|---|---|---|
| **Always-on instructions** | `.github/copilot-instructions.md` | Automatically applied to every Copilot chat request in the workspace |
| **Prompt files** | `.github/prompts/*.prompt.md` | Invoked manually with `/` in the chat (e.g., `/bug-ticket`) |
| **File instructions** | `.github/instructions/*.instructions.md` | Automatically applied when Copilot works on matching files (e.g., `*.spec.ts`) |

---

## Usage

Open the Copilot Chat panel in VS Code and type `/` to see all available prompts:

### QA Daily Assistant prompts

| Type in chat | What you get |
|---|---|
| `/bug-ticket` | Structured bug report ready for your tracker |
| `/acceptance-criteria` | Given/When/Then ACs for a user story |
| `/test-cases` | Test cases with traceability matrix |
| `/regression-tests` | Prioritized regression plan with impact analysis |
| `/test-strategy` | Full test strategy document |
| `/exploratory-charter` | Time-boxed exploratory testing charter |
| `/test-summary-report` | Test execution report with go/no-go |
| `/release-risk-assessment` | Risk-scored release readiness evaluation |

### Example prompts

```
/bug-ticket When I click Export PDF on the dashboard, the file downloads empty. Happens on Chrome and Firefox, not Safari.

/acceptance-criteria As a team admin, I want to invite members via email so I can grow my team without contacting support.

/test-cases User story: [paste story]. ACs: [paste ACs]

/regression-tests We refactored authentication from session-based to OAuth2. Login, signup, and password reset were all affected.

/test-strategy B2B SaaS for project management. React frontend, Node.js backend, PostgreSQL. Team of 8 devs, 2 QA. Weekly deploys.

/exploratory-charter New notification preferences page — users can configure email, push, and SMS per category.

/test-summary-report Sprint 23: 200 cases, 185 passed, 10 failed, 5 blocked. Found 12 bugs: 2 critical (fixed), 4 major (1 open), 6 minor.

/release-risk-assessment v5.0: new payment flow, MySQL to PostgreSQL migration, 3 open major bugs with workarounds. No performance testing done.
```

### Playwright auto-applied instructions

When you ask Copilot to write or review tests in files matching `**/*.spec.ts` or `**/tests/api/**`, it automatically enforces:

- Page Object Model for E2E tests
- Typed API clients for API tests
- Correct selector priority (`getByRole` over CSS)
- No `waitForTimeout`
- Proper fixture patterns

---

## Customising

Every file is plain Markdown — edit them to match your team's conventions:

- **Bug ticket fields**: add/remove fields to match your Jira or Linear setup
- **Severity definitions**: adjust to match your team's classification
- **AC format**: switch from Given/When/Then to another format
- **Test case template**: add columns like "Automation Status" or "Test Environment"
- **Playwright glob patterns**: update `applyTo` in the instructions files to match your folder structure

---

## Also available for Cursor

If your team uses Cursor IDE, check out the companion repo:
[cursor-qa-skills](https://github.com/thaisfreitas/cursor-qa-skills)

---

## Repository structure

```
vscode-qa-skills/
  .github/
    copilot-instructions.md              # Global QA context (always-on)
    prompts/
      bug-ticket.prompt.md
      acceptance-criteria.prompt.md
      test-cases.prompt.md
      regression-tests.prompt.md
      test-strategy.prompt.md
      exploratory-charter.prompt.md
      test-summary-report.prompt.md
      release-risk-assessment.prompt.md
    instructions/
      playwright-e2e.instructions.md     # Auto-applied to *.spec.ts files
      playwright-api.instructions.md     # Auto-applied to tests/api/** files
  README.md
```

---

## License

MIT
