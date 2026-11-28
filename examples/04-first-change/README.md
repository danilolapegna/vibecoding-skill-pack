# One change from request to review

A teammate asks for an empty state on the orders page. “Show a friendly message when there are no orders” leaves a decision open. What should happen if the request fails? An operator who sees “No orders yet” may stop looking for orders that are waiting to ship.

The [example spec](product-spec.md) names three outcomes before any build prompt is written. Use it as a small input to the installed pack, or take the same steps by hand.

## Draft the change

From a project with the [pack installed](../../INSTALL.md), give Claude Code the spec or point it to the file. For an existing app, include the orders route and the command you use to run its tests.

> Use the engineering-brief and vibecoding-engineer skills on this orders-page spec. Produce the brief and one build prompt. Keep the empty result and the unavailable backend as separate outcomes. For each, name what the operator should see and the check that would fail if the wrong message appeared. Leave implementation until the brief is reviewed.

Read the brief first. It should identify the request that drives the page and define which responses count as empty. The build prompt should ask for a normal case, an empty response, and an unavailable response. Give the reviewed prompt to the coding agent together with the spec and the relevant code context.

## Run two checks

Use your own orders page and test suite for a real candidate. For a worked fixture with a runnable browser test, use the [orders recovery recipe](https://github.com/danilolapegna/awesome-playwright/tree/main/recipes/orders-recovery):

- `npm test` checks the normal, empty, and unavailable states.
- `npm run test:fault` makes the fixture display an empty message for a failed request. The recovery test should fail on the missing error message and save a trace you can open locally.

The [mechanical-verification demo](../03-mechanical-verification/README.md) covers a different question: whether a site crawl even visits the page where a visible error occurs.

## Fill the review note

Use the [copyable template](../../templates/delivery-evidence.md) on the actual candidate. This is how it reads for the browser fixture:

| Field | Example |
|---|---|
| Claim | A failed orders request leaves an error and a retry action visible. A successful response with no orders shows “No orders yet.” |
| Candidate | The commit printed by `git rev-parse HEAD` in the fixture checkout, tested on local Chromium. |
| Normal case | Run `npm test`. Check the passing recovery test: after Retry, order 1042 appears. |
| Deliberate fault | Run `npm run test:fault`. The same check fails on the missing error text because the fixture shows the empty state. Attach the trace or keep it with the review. |
| Boundary | The error response is simulated. Production API behavior, account permissions and real order data need their own checks. |
| Review decision | Record what actually happened in your run. Use the [delivery audit](../../.claude/skills/delivery-readiness-audit/SKILL.md) to decide whether other checks are needed. |
