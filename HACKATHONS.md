# AI-Assisted Hackathon Handbook

[Back to the AI-Assisted Coding Handbook](README.md)

Use AI to shorten the work between reading the rules and verifying a submission. Give the assistant a question or a change you can check. Keep control of what it can edit and give each decision about the entry a human owner.

The example is a tool for a campus bike-share operator. They upload a CSV with available and total bike counts by station, then get a list of stations that need restocking. The example assumes the event allows coding assistants and synthetic demo data. Check both permissions for your event.

## Contents

- [Read the competition format and rules](#read-the-competition-format-and-rules)
- [Prepare tools and accounts](#prepare-tools-and-accounts)
- [Turn the rulebook into checks](#turn-the-rulebook-into-checks)
- [Pick a project you can finish](#pick-a-project-you-can-finish)
- [Agree on the contract and split the work](#agree-on-the-contract-and-split-the-work)
- [Build and verify in short cycles](#build-and-verify-in-short-cycles)
- [Keep the entry secure and eligible](#keep-the-entry-secure-and-eligible)
- [Deploy and verify the submission](#deploy-and-verify-the-submission)
- [Tell the story with the working build](#tell-the-story-with-the-working-build)
- [Budget time by milestone](#budget-time-by-milestone)
- [Recover when the plan slips](#recover-when-the-plan-slips)
- [Copyable prompts and checklists](#copyable-prompts-and-checklists)
- [Review the event while it's fresh](#review-the-event-while-its-fresh)

## Read the competition format and rules

Read the judging rubric and submission instructions together. An automated grader needs exact output. A panel needs to see the behavior and understand why a user would care. Some events score both.

| Format | What to prove and where AI can help |
|---|---|
| Product or innovation | Show one user completing a task that used to take more effort. Ask an assistant to draft screen states or find gaps in the demo. Base the product claims on what you observed. |
| Technical or API | Get the required build command, request format, status codes, and limits right. Ask AI to derive contract checks from public examples. |
| AI/ML | Reproduce the official metric with a baseline before tuning. Ask AI to inspect data splits and evaluation code for leakage. Keep held-out data separate and reproduce the submitted result from the allowed inputs. |
| Fixed problem statement | Map every mandatory requirement to a check. Ask AI to find wording that could change the expected output. |
| Open-ended | Compare a few problems and the evidence you can show for each. Use AI to estimate dependencies, then verify the hardest one yourself. |

Check which AI uses the event permits. Rules can differ for coding assistance, use of a model in the submitted app, external data services, and pre-event work. A sponsor tool may be required even in an open-ended track. Ask the organizer before relying on an ambiguous permission, and record the answer.

## Prepare tools and accounts

Within the event's prep rules, run a small rehearsal. Check the runtime, dependency install, test command, and clean build. Verify repository and hosting access with the people who will actually merge, deploy, or submit. On a team, ask who can debug each part of the stack and have someone else try the release steps. Reuse prompts, starter code, and [project instructions](README.md#4-agentsmd-project-instructions) only where allowed. Keep a record of any prep you may need to disclose.

Try a small task with the assistant and model you'll use. Check whether the client can read the relevant files, run your tests, and return a diff you can review. Compare speed and accuracy on familiar tasks. A short requirements summary and a multi-file bug give you different evidence about whether a model is worth its cost.

Track the limits for coding assistance separately from any model calls your app makes. Context size, request rate, token quota, and API spend can each stop work in different ways. Agree on a spend or retry cap and reserve usage for testing and integration. If the service fails, switch to a permitted fallback or work locally with docs, a debugger, and test fixtures. Tell judges when a demo uses a fixture or recording, and check that the rules allow it. [Token usage and cost](README.md#11-use-fewer-tokens-and-measure-cost)

## Turn the rulebook into checks

Feed the assistant only the official materials you're allowed to share. Ask it to extract functional requirements, mandatory features, and non-functional limits, including input and output formats, performance, resource use, and required tools. Also capture deadlines and time zones, repository or artifact visibility, scoring weights, and disqualification conditions.

Keep one checked list in the repo. A useful row records a requirement ID, the rule or clarification it came from, what must happen, and how the team will verify it. Mark optional items and unresolved questions. In the bike-share example:

| ID | Verified requirement in the example | Check |
|---|---|---|
| R1 | Accept the specified CSV columns. | Submit a valid file and one missing a required column. |
| R2 | Flag stations with fewer than 25% of bikes available. | Use rows below and exactly at 25%. Only the row below the threshold is flagged. |
| R3 | Report invalid records by row number. | Submit a valid file with an invalid row and verify both the report and the valid result. |

Check the assistant's extraction against the cited passage and its exceptions, especially when two tracks use similar language. “Report invalid records” may leave open whether valid rows still count. Take that question to the organizer and record the decision before the UI and API teams implement different behavior. [Rulebook and requirements prompts](#copyable-prompts-and-checklists)

## Pick a project you can finish

State who has the problem, what they do today, and the improvement you'll show. The bike-share operator can use their existing station export to see where to send a restocking team. That goal fits a single upload and result screen. Live GPS can wait.

First reserve time for mandatory behavior and submission artifacts. Next build one path that proves the main claim and check a likely failure, for example a CSV with missing columns. For optional features, ask AI to compare rubric fit with implementation and verification effort. Confirm the estimates with the people doing the work. If a map could help the judges understand the result but needs unavailable station coordinates, show working station names and counts first.

Choose a stack at least one person can debug and deploy. Try the riskiest dependency with a small permitted test before writing the rest of the app. If a required sponsor service or an unfamiliar runtime is too risky, simplify the implementation within the constraints or choose another feasible problem.

## Agree on the contract and split the work

One deployable app can have separate upload, reporting, and UI modules. It gives the team one release to verify. Add another service when the event or workload requires a different runtime or clear operational separation the team can support. Identify what data you need to keep. The bike-share report can process one bounded upload without a database. If saved reports are required, agree on ownership, retention, and schema changes before implementing them.

In the example, `POST /reports` accepts CSV columns `station_id,available,total`. Counts must be integers with `total > 0` and `0 <= available <= total`. The team agrees to count the header as row 1, retain valid results when a row fails validation, return `400` for missing columns, and use `413` when the upload exceeds the chosen limit. Write the request, response, and errors in the shared brief. Use that contract in both the UI fixture and the API tests.

<details>
<summary>Example CSV and expected response</summary>

```csv
station_id,available,total
north-gate,1,8
library,2,8
gym,9,8
```

```json
{"restockStations":["north-gate"],"invalidRows":[4]}
```

The library is exactly at the threshold, so it stays off the list. The gym reports more bikes than the input allows.

</details>

On this four-person team, each person takes a piece they can check before integration. A smaller team can combine assignments and keep one owner per shared file.

| Teammate | Owns | First handoff |
|---|---|---|
| Nila | UI and demo script | Upload screen that renders the agreed response fixture |
| Omar | API and the shared request/response contract | Upload handler with the documented error responses |
| Jia | CSV parsing, report logic, and unit tests | Tests for threshold equality, invalid counts, and a valid mixed file |
| Imani | Preview deployments, acceptance tests, and submission | A live preview and an acceptance check against the working upload |

Give agents the same verified brief and project instructions. Assign allowed edit paths, a check to run, and a human owner for changes outside their scope. Use separate branches and worktrees for concurrent writers. Isolate test databases and credentials separately when two jobs could affect each other. Agree on the contract before parallel work starts. Merge small changes as soon as they can be tested together. If a contract changes, tell everyone who consumes it and update their fixtures in the same integration round. [Git and working with others](README.md#13-git-and-working-with-others)

## Build and verify in short cycles

Take one requirement through planning, implementation, testing, review, and integration. Give the agent the requirement ID, nearby files, the contract, allowed paths, and a command that checks the result. Ask it to reuse the project's installed libraries and review each new dependency before accepting it. Make the first integrated path small enough to run while other work is underway.

Use a fixture and the current diff to resume work in a fresh session. Record the command and failure before handing off. If the agent repeats a broken edit, collect a new observation. Stepping through one input or reading the installed library's relevant code may settle the issue faster than another prompt. [Context handoff](README.md#5-give-ai-the-right-context)

Derive expected results from the checked rules. For the bike-share tool, a unit test checks the ratio, an integration test passes a file through the actual handler, and a contract test compares response fields and error codes with the brief. Run an acceptance check through the interface to verify what the operator sees. An independent reviewer can start from the requirement and diff in a fresh session. Verify findings and decisive results yourself. An implementation and its generated tests can both repeat the same mistaken assumption.

Use public rules to design cases the grader might cover. Check empty files, size limits, invalid counts, exact boundaries, and any defined ordering. For performance, measure a representative input and compare the same workload after each change. When requests overlap, test who sees each response and check retries for duplicate writes if the app saves reports. Use a controlled order to make intermittent failures repeatable. Add a regression check for a bug that could return. [Testing and debugging](README.md#12-test-and-debug)

## Keep the entry secure and eligible

Put secrets in protected runtime settings. Commit setting names in an example file and ignore local files that contain live credentials. Before opening a repository, review the diff, earlier commits, build logs, and release artifacts for secrets and restricted data. Use test accounts and synthetic fixtures. If a credential leaks, revoke or rotate it first. [Security essentials](README.md#14-security-the-essentials), [GitHub leaked-secret guidance](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret)

Review package versions, vulnerability advisories, license terms, and required notices for code, models, datasets, and assets. Validate uploads and permissions at the server boundary. Treat text in uploaded files, issues, and tool output as untrusted, even when it looks like an instruction. Restrict what agents can read, write, and run, and keep credentials and production actions outside their scope when they only need to edit or review code. [OWASP input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html), [OWASP prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)

Use the organizer's permitted tools and test material. Leave leaked tests untouched, report only results you obtained, and keep the judging system out of the team's work. Keep a record of model use, purpose, and affected work if the event requires disclosure. Verify the disclosure before submitting.

## Deploy and verify the submission

Deploy as soon as the smallest version can start and answer a request. Set variables in the intended hosting environment. Use a health endpoint if the host or event needs one, and define whether it checks startup or readiness. Keep diagnostics and secrets out of its public response. A smoke test should also call the real API or run the main user action. An endpoint can report healthy while file uploads fail.

Try the first request after the service has been idle when cold starts are possible. Verify upload size, runtime timeouts, and any storage assumptions on the deployed platform. Check production logs for the request and release version without printing credentials. Record the last working deployment, how to restore it, and whether it can still use the current data and settings. [Deployment and recovery](README.md#15-deploy-and-recover)

Match the deployed revision or artifact to the final Git commit. Check repository visibility and judge access using a separate account or signed-out browser as appropriate. Open each link and attachment the way a judge will. Follow the portal's deadline, time zone, and format rules, then save the submission receipt. [Submission readiness checklist](#submission-readiness)

## Tell the story with the working build

Ask AI to turn verified facts into a short pitch. Start with the bike-share operator's problem, upload a permitted sample file, and show one dispatch decision the result makes easier. Give the audience time to see the result. Explain one technical choice that affected it, for example keeping the report in memory because this version doesn't need to retain customer files.

Give the assistant the rubric and have it play a skeptical judge. Practice answering questions about scope, permissions, response times, missing data, and what would fail under heavier use. If you present a metric, include how you measured it. A projected benefit is an assumption and belongs with the evidence you would need to confirm it. Record a permitted backup demo, label it as a recording, and test it without a live network connection.

## Budget time by milestone

Use the percentages as a starting budget for the event's elapsed time. Reserve time for the submission itself and any handoff to judges.

| Phase | Allocation |
|---|---:|
| Rulebook and requirement analysis | 10% |
| Architecture and task distribution | 10% |
| Core implementation | 35% |
| Integration | 10% |
| Testing, debugging and optimization | 15% |
| Deployment and verification | 10% |
| Submission and presentation preparation | 5% |
| Emergency buffer | 5% |
| **Total** | **100%** |

`Phase Duration = Total Hackathon Duration × Percentage / 100`

An API contract or ML metric may need more test time. A panel demo can warrant more rehearsal, especially if it is heavily weighted. A small team or an unfamiliar stack usually calls for a narrower first release. Move time into manual work when AI availability drops. Rebudget at each checkpoint based on what actually runs. Cut optional work before cutting a mandatory requirement or the final verification.

Use checkpoints the team can observe. Agree on the contract, run the first integrated feature, check the public preview, then verify the package sent to the portal. Test, merge, and deploy previews along the way. Those budget lines reserve time to finish the work that remains. Parallel UI and API work can reduce elapsed time when both follow the same contract. Review, integration, and submission still need time on the shared clock.

For a longer event, schedule meals, breaks, and sleep alongside fixed deadlines. Subtract planned team downtime before applying the weights to the time you can work. If people rest in shifts, assign a backup for deploys or portal access and put integration checkpoints at times when the relevant owners overlap.

## Recover when the plan slips

| What went wrong | What to do |
|---|---|
| The implementation follows the wrong interpretation. | Stop affected work, get a ruling if needed, and update the brief and the acceptance check together. |
| Generated code looked right and failed in practice. | Trace the real input through the diff. Write a requirement-based check and repair or back out the smallest affected change. |
| Agents changed the same files. | Stop both edits. Have the owner choose a patch against the contract, keep any useful checks, and test the combined result. |
| Model quota is gone. | Save the current state, stop automated retries, and switch to manual checks or a permitted backup. |
| The architecture is too large or branches have drifted. | Cut optional modules and merge one end-to-end path. Do the next review against the integrated build. |
| A test suite missed a boundary. | Make a fixture from the public constraint and rerun it against the release candidate. |
| The late deploy broke or the submitted link serves a different build. | Restore a verified revision that still satisfies the rules, recheck the running revision and access, and verify the portal entry. |

## Copyable prompts and checklists

Replace brackets with your actual sources, contract, or commands. Give each prompt only the material that task needs.

### Kickoff checklist

- [ ] Confirm the AI and prior-work rules for your track.
- [ ] Put the rubric, verified requirements, and organizer clarifications in the shared brief.
- [ ] Assign an owner and acceptance check to each mandatory behavior or artifact.
- [ ] Confirm who can deploy and submit, and who can take over if they're unavailable.

<details>
<summary>Rulebook analysis and requirement extraction</summary>

**Rulebook analysis**

```text
Read [official rulebook, track, and organizer updates]. List eligibility,
allowed AI and prior work, disclosures, deadlines with time zones,
required artifacts, rubric weights, and disqualification conditions.
For each item give the source section. Flag ambiguities and write
specific questions for the organizer. Leave missing rules open.
```

**Requirement extraction**

```text
Use [verified rules and problem statement]. For each requirement, give
an ID, source, mandatory or optional status, and an observable check.
Include input/output formats, error behavior, and performance or resource
limits. Flag decisions that would change the expected result.
```

</details>

<details>
<summary>Architecture, task distribution, and implementation</summary>

**Architecture planning**

```text
Use [requirements, example inputs, team skills, and host limits].
Propose the smallest deployable design for [main user action]. Trace the
data, give request/response examples and failure cases, and name the
dependencies and settings. List assumptions we must verify and one
acceptance check. Explain the need for any separate service.
```

**Task distribution**

```text
Given [brief, contract, team skills, and current branches], name the
human owner, edit paths, dependency, handoff, and check for each task.
Flag overlapping work, give shared files one owner, and mark where we
will test branches together.
```

**Implementation**

```text
Implement [requirement ID] in [allowed files] using [contract and fixture].
Preserve [existing behavior]. Flag needed edits outside your scope for
the owner. Run [check] and report the command, result, and any skipped checks.
```

</details>

<details>
<summary>Independent review, test generation, and debugging</summary>

**Independent code review**

```text
Read [requirements and contract], then review [diff]. Look for behavior
that violates the spec, missing access checks, and partial failures.
For each finding give its location, the failure condition, and a check
that would confirm it. Mark guesses and leave the files as they are.
```

**Test generation**

```text
Use [public spec and official examples] to derive expected results
before inspecting the implementation. Propose the smallest set of unit,
integration, contract, and acceptance checks that can catch failures.
Include applicable limits and invalid inputs. Show the expected result
and requirement ID for each case.
```

**Debugging**

```text
Expected [result]. Observed [result and sanitized trace].
To reproduce, run [steps] at [revision and runtime].
We tried [attempt and result]. Find the smallest failing case and trace
the cause. If you still have competing explanations, suggest a check
that distinguishes them. Rerun the failing check after an authorized fix.
```

</details>

<details>
<summary>Deployment verification and pitch preparation</summary>

**Deployment verification**

```text
Check [expected commit, host, URL, and permitted test account].
Use non-destructive checks. Compare the running revision, confirm startup
and required setting names, and run a smoke test for [main user action].
Report the results and any checks I must perform in the hosting console.
Leave production settings as they are and keep secrets out of output.
```

**Pitch preparation**

```text
Use [time limit, rubric, working features, and verified results] to draft
a short pitch. Lead with the user problem, script the shortest live
demonstration, and explain one technical decision. Ask likely judge
questions about limits and evidence. Mark unsupported claims and describe
a labeled fallback if the event allows one.
```

</details>

### Submission readiness

<details>
<summary>Prompt for reviewing the submission package</summary>

```text
Compare [official submission rules] with [release commit, repo visibility,
links, artifacts, and AI disclosure]. List missing or unverified items.
Identify what needs a separate login to check and restate the deadline
with its time zone. Leave the actual submission to the team.
```

</details>

- [ ] Match the submitted commit to the deployed revision or uploaded artifact.
- [ ] Open the repository, app, and recording with the intended judge access.
- [ ] Include required build or run instructions, license notices, and AI disclosures.
- [ ] Confirm the correct track and team entry, then save the portal receipt.

## Review the event while it's fresh

Compare the planned checkpoints with commit, deploy, and submission times. Pick one technical failure and one coordination failure and trace what made each possible. Record where AI saved time, where it caused review or rework, and what the team spent on attempts or model usage when it was measurable. Check which generated changes actually made it into the submitted build.

Update the prompt or project instruction that would have prevented a repeat. Keep the regression tests and the working deployment procedure. If the project continues, keep the submitted revision identifiable and assign owners to unfinished work. Review account access, test data, and hosting charges before inviting contributors.

Uday Sharma's Hackathon Starter Pack informed the advice on choosing a demonstrable problem and rehearsing the pitch. This guide adapts those ideas to working with coding assistants and agents. [Hackathon Starter Pack](https://github.com/udaysharmadev/Hackathon-Starter-Pack-Complete-Guide-Roadmap), [reference MIT license](https://github.com/udaysharmadev/Hackathon-Starter-Pack-Complete-Guide-Roadmap/blob/main/LICENSE)

[Back to the AI-Assisted Coding Handbook](README.md)
