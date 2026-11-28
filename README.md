# Vibecoding Skill Pack

**Your coding agent says the change is done. What would convince the person reviewing it?**

Four Claude Code skills take one feature from a request to a technical brief, build prompts, and a delivery audit. The skills are reusable Markdown instructions. Start with a local demo where an orders page passes a code check while showing an error in the browser.

[Try the demo](#try-a-check-that-can-fail) · [Use it on one change](examples/04-first-change/README.md) · [Install the pack](INSTALL.md) · [Copy the review template](templates/delivery-evidence.md)

<p align="center">
  <img src="assets/hero.png" width="880" alt="Write the brief, build the change, run code and browser checks, then audit the delivery claim.">
</p>

## Try a check that can fail

The demo has an orders page that returns HTTP 200 and displays an error. The changed-code check passes. The browser check catches the error when it visits the page. Take the orders page out of the route list and the browser check turns green with the same bug still present.

Run both cases in a local fixture with Git, Node.js 20 or later, npm and Chromium. Setup downloads the tools and browser. The runs use localhost and call no model.

```bash
git clone https://github.com/danilolapegna/vibecoding-skill-pack.git
cd vibecoding-skill-pack/examples/03-mechanical-verification
npm ci --ignore-scripts
npx playwright install chromium
node run.mjs broken
node run.mjs omitted-route
```

`broken` prints `gates: exit 0` and `crawl: exit 1`. Its command exits 1 on purpose. Run `omitted-route` next. Both checks exit 0. Open the `L3-*.json` crawl report in each printed evidence directory and look at `results[].route`. The first run includes `/orders`; the second lists only `/` and `/help`.

The [full demo](examples/03-mechanical-verification/README.md) includes a healthy run, a code-only failure and a check that rejects evidence gathered before a subsequent code change.

## Where to start

<p align="left">
  <a href="examples/04-first-change/README.md"><img src="assets/plan.png" width="49%" alt="Plan a change. What should be true when the change is done?"></a>
  <a href="templates/delivery-evidence.md"><img src="assets/review.png" width="49%" alt="Review a patch. Which check would fail if the patch were wrong?"></a>
</p>

### I have a feature request

Start with [one change](examples/04-first-change/README.md). The example starts with “add an empty state” and turns it into three cases a reviewer can tell apart: orders present, orders empty, and orders unavailable. Bring a similarly small requirement to your project and ask for a brief and build prompt. Read both before handing the prompt to the coding agent.

### I already have a patch

Open the [review template](templates/delivery-evidence.md). Write the exact behavior, identify the candidate commit, and link the check on that commit. Add one deliberately broken case where the check should fail. Use the [audit skill](.claude/skills/delivery-readiness-audit/SKILL.md) to resolve missing or stale evidence before making a release claim.

## What each skill leaves behind

| When | Skill | What to open next |
|---|---|---|
| You're changing an existing project | [Codebase onboarding](.claude/skills/codebase-onboarding/SKILL.md) | `context/codebase-state.md` with the files, conventions and commands that matter |
| You're turning an idea into a buildable change | [Engineering brief](.claude/skills/engineering-brief/SKILL.md) | `engineering-brief.md` with the decision, scope and acceptance criteria |
| A coding agent needs instructions | [Vibecoding engineer](.claude/skills/vibecoding-engineer/SKILL.md) | `deliverables/vibecoding-engineer/` with prompts tied to requirements and failure modes |
| The candidate is ready for review | [Delivery readiness audit](.claude/skills/delivery-readiness-audit/SKILL.md) | A verdict with observed checks and any remaining runtime proof |

These are Markdown instructions. Claude Code runs the workflow in your project. [Install the complete pack](INSTALL.md#install-into-a-project) for the four skills and three project rules, or [copy just the skills](INSTALL.md#install-only-the-skills-with-the-skills-cli) into a supported host. The CLI demo is optional and runs independently.

## Failure Mode Registry

The [registry](.claude/skills/vibecoding-engineer/SKILL.md#failure-mode-registry-canonical-reference) pairs 38 ways a delivery can go wrong with a preventive pattern and a way to check it. Pick the entry that matches the risk in your change.

| If your review could miss this | Ask for this evidence |
|---|---|
| **FM-27. The tests agree with a wrong implementation.** | Define the expected result from the requirement, then show the check failing on a deliberate fault. |
| **FM-34. An error looks like an empty result.** | Exercise real data, a successful empty result and an unavailable backend. Record what the user sees in each case. |
| **FM-38. An old “can't run it” gets copied into a new report.** | Try the command on the current candidate and keep the output that shows what is still blocked. |

For a browser behavior check you can adapt, see the [orders recovery recipe](https://github.com/danilolapegna/awesome-playwright/tree/main/recipes/orders-recovery) in Awesome Playwright. For the business context of the missing-route example, see [how we check the test itself](https://danilolapegna.com/ai-automation#lab-proof).

## Contribute

Open an issue with the symptom, the smallest example that reproduces it, and a proposed check. The [changelog](CHANGELOG.md) records changes to the rules and skills.

MIT · [Danilo Lapegna / DL Solutions](https://danilolapegna.com) · [LICENSE](LICENSE)
