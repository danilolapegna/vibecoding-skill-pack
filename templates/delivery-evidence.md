# Delivery evidence for one change

Copy this page into a pull request or attach it to a handoff. Fill one copy per claim that matters to the reviewer. An empty field is a question to resolve before calling the change verified.

| Field | Fill this in |
|---|---|
| Claim | Who does what, and what outcome should they see? Link the requirement that defines it. |
| Candidate | Commit SHA and environment or build identity that the check actually exercised. |
| Normal case | Setup, command or steps, expected and observed outcome, and a link to the output. |
| Deliberate fault | The one thing you changed in a disposable fixture, the exact check that should fail, and where it actually failed. |
| Boundary | A role, path or runtime this evidence leaves open. Say how to check it if it matters to release. |
| Review decision | Verified for this claim, runtime proof pending, or incomplete. Name the next check if there is one. |

Repeat the check if the candidate or relevant environment changes. Open [a filled example](../examples/04-first-change/README.md#fill-the-review-note) to see what belongs in each field.
