# AI-Assisted-Coding-Handbook

**Build with AI. Understand the important parts. Check that they work.**

Version **2.0**

If you're new to coding assistants, start with [the everyday workflow](#1-the-everyday-workflow) and [how to write a good prompt](#6-how-to-write-a-good-prompt). If you already use an agent, [Quick lookup](#16-quick-lookup) takes you straight to the task. An editor, one assistant, and your project's usual checks are enough to get started.

## Specialized guides

[AI-Assisted Hackathon Handbook](HACKATHONS.md) covers competition rules, parallel work with agents, and how to verify a submission before the deadline.

## Contents

1. [The everyday workflow](#1-the-everyday-workflow)
2. [Tools: start small](#2-tools-start-small)
3. [Plan the next useful thing](#3-plan-the-next-useful-thing)
4. [AGENTS.md: project instructions](#4-agentsmd-project-instructions)
5. [Give AI the right context](#5-give-ai-the-right-context)
6. [How to write a good prompt](#6-how-to-write-a-good-prompt)
7. [Understand the generated code](#7-understand-the-generated-code)
8. [Useful skills by situation](#8-useful-skills-by-situation)
9. [MCP: connect an outside tool](#9-mcp-connect-an-outside-tool)
10. [Hooks and automation](#10-hooks-and-automation)
11. [Use fewer tokens and measure cost](#11-use-fewer-tokens-and-measure-cost)
12. [Test and debug](#12-test-and-debug)
13. [Git and working with others](#13-git-and-working-with-others)
14. [Security: the essentials](#14-security-the-essentials)
15. [Deploy and recover](#15-deploy-and-recover)
16. [Quick lookup](#16-quick-lookup)

## 1. The everyday workflow

1. **Say what should happen.** Describe one feature or bug.
2. **Let AI inspect the existing code.** It should find the relevant files first.
3. **Make one useful change.** Keep unrelated cleanup separate.
4. **Run checks.** Ask AI to test its work; try the main action yourself too.
5. **Review and save.** Read the changes, ask about anything unclear, then commit with Git.

For a small edit, one message may be enough. For a large feature, agree on a short plan first.

You're done when you can show that the requested behavior works, explain the important parts of the diff, and say which checks passed or still need attention.

## 2. Tools: start small

Start with these tools.

- An editor, such as VS Code.
- One coding assistant, such as Codex, Claude Code, Copilot or Antigravity.
- Git to save and review changes.
- The project's usual way to run and test the app.

For websites, also use the browser's developer tools to inspect errors and failed requests.

<details>
<summary>Prompt for inspecting an existing project</summary>

### Opening an existing project

Paste this:

```text
Inspect this project without changing files.
Tell me:
1. How to install dependencies and run the app.
2. How to run tests, code checks, and the build.
3. Which files handle [the feature I care about].
4. Whether any existing checks already fail.

Use the project's existing tools. Do not print secret values.
```

Save the commands that work. Record any existing failure with the command and the first relevant error, so you can tell whether your edit introduced a new one. Ask what an unfamiliar command reads or changes before you run it.

</details>

## 3. Plan the next useful thing

For a new app, pick the first useful action a person should be able to complete. For expense tracking, start with entering an expense, saving it, and seeing it in a list. Charts and exports can come afterward. For a small bug, the reproduction and expected result are usually enough.

<details>
<summary>Project brief and planning prompt</summary>

```markdown
# Project brief
Who is it for?
What problem does it solve?
What is the first useful action a user should complete?
What must work in the first version?
What can wait?
What data will it store, and who can access it?
Where will it run?
```

Then ask:

```text
Use this brief to suggest a simple approach.
Explain the main parts and how data moves between them.
Give me a short plan where each step produces something I can check.
Start with one working user journey. Leave extra features for later.
Point out decisions I need to make before implementation.
```

</details>

## 4. AGENTS.md: project instructions

`AGENTS.md` is a text file containing instructions the coding assistant should reuse in that project. Put it at the repository root for tools that support it.

Keep it short. Include working commands and unusual project rules. Put the current task in your message.

<details>
<summary>Copyable project instructions</summary>

### Copyable template

Replace the bracketed parts and delete anything you do not need:

```markdown
# Project instructions

## Commands
- Run app: [command]
- Run tests: [command]
- Check code: [command]
- Build: [command]

## Important project rules
- [Compatibility or data rule that is easy to miss.]
- [Generated files to avoid editing directly, if any.]

## When making changes
- Inspect the relevant code first.
- Preserve unrelated local changes.
- Use existing libraries and patterns unless a change is needed.
- Test the changed behavior and report what passed or failed.
- Explain important changes in plain language.
```

</details>

Codex layers project instructions and supports overrides. Claude Code 2.1.277 and later can read `AGENTS.md` directly in supported sessions. By default, project-level Claude instructions take precedence when present. If you keep both files, you can import the shared one by putting `@AGENTS.md` in a neighboring `CLAUDE.md`. Check what your client actually loaded. [Codex instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Claude instructions](https://code.claude.com/docs/en/memory#agentsmd)

Add a separate project document when the team repeatedly needs the information, for example a deployment procedure or a shared API contract.

## 5. Give AI the right context

**Context means the information AI uses to do the task.**

| Task | Useful information |
|---|---|
| Fix a bug | Steps to reproduce, exact error, expected result |
| Change a page | Screenshot, page URL/path, expected appearance |
| Add a feature | User action, rules, examples of success and failure |
| Use a library | Installed version and official documentation |
| Continue old work | Goal, changes made, checks run, next step |

Start with the affected files or let the assistant find them. For a long log, give it the first relevant error and a few lines around it. Keep the full log available locally and remove secrets from anything you share.

<details>
<summary>Handoff template for a stuck session</summary>

### When a conversation becomes confused

Ask it to stop editing and summarize the facts. Start a new conversation if it keeps repeating mistakes or mixing unrelated tasks.

Copy this handoff into the new conversation:

```text
Goal:
Project and branch:
What changed:
What works:
What still fails:
Checks already run:
Relevant files:
Next step:

Verify the current files and Git state before continuing.
```

Check the handoff against Git and the current files before the new session starts editing.

</details>

## 6. How to write a good prompt

Write a normal message that says what should happen, what the assistant needs to know, and how you'll check the result. A button label may take one sentence. A CSV export needs examples of who can download it and what the file should contain. Save a template if you find yourself giving the same instructions repeatedly.

<details>
<summary>Main template, reviewer roles, and a worked CSV example</summary>

### The main template

```text
ROLE (optional)
[A useful perspective, such as accessibility reviewer.]

GOAL
[What should the user be able to do?]

CONTEXT
[Current behavior, relevant page/files, screenshot, or exact error.]

RULES
[Things to preserve, tools to use, or changes to avoid.]

DONE WHEN
[Specific examples that must work, including a failure case if relevant.]

HOW TO WORK
Inspect the relevant code first. Make a focused change and run useful checks.
Ask me if a missing decision would change the result significantly.

FINISH WITH
What changed, how you checked it, and anything still uncertain.
Explain unfamiliar parts briefly.
```

You can shorten this for easy tasks. The headings help organize information; they are optional.

### "Act as" and "perform as": when a role helps

A role tells the assistant which perspective to use. You can write "act as," "perform as," or simply describe the job. There is no special command to activate.

Name the checks you expect the reviewer to perform.

| Situation | Useful role instruction |
|---|---|
| Development | Act as a code reviewer. Look for incorrect behavior and missing tests. |
| Security | Review this endpoint for authorization problems, especially access to another user's data. |
| Frontend | Act as an accessibility reviewer. Check keyboard use, labels, focus, and error messages. |
| Database | Review this PostgreSQL migration for data loss, locking, and compatibility with the old app. |

Example:

```text
Act as an accessibility reviewer for this checkout form.
Check keyboard navigation, field labels, focus, and error messages.
Report each problem with its location, effect on the user, and suggested fix.
Do not edit yet. State which checks you could not perform.
```

Give the reviewer the relevant files and ask for evidence and any checks they could not run. Anthropic documents roles as a way to focus behavior and tone. [Role prompting guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#give-claude-a-role)

### Filled-in example

```text
GOAL
Let users download their own expenses as a CSV file.

CONTEXT
The dashboard already lists expenses. Find its data-loading code and reuse
our existing ownership rules.

RULES
Keep the current layout. Do not add a new dependency unless needed.
Do not change unrelated features.

DONE WHEN
- A signed-in user can download their own expenses.
- They cannot download another user's expenses.
- A user with no expenses gets a valid file with column headings.
- Values containing commas or quotes export correctly.

HOW TO WORK
Inspect the existing flow, implement the feature, and run relevant checks.

FINISH WITH
Explain the changed files, permission check, and test results.
```

</details>

### Six habits for better results

1. **Name the action.** Say "implement," "investigate," "explain," or "review." Make clear whether files should change.
2. **Replace vague words with checks.** Instead of "make it better," specify the behavior, audience, or problem.
3. **Include relevant evidence.** Give the error, screenshot, file, example, or reference the assistant needs.
4. **Explain important constraints.** "Keep the response format because an older mobile app depends on it."
5. **Describe the output.** "Return a short list with file, problem, suggested fix, and test result."
6. **Check and revise.** Try the result against the same requirements. Correct the prompt using what failed.

These habits adapt OpenAI's guidance on clear instructions, examples, and evaluating prompt changes to everyday coding tasks. [OpenAI prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)

<details>
<summary>Examples, corrections, and short prompts</summary>

### Show an example when words are not enough

Examples help communicate formatting or behavior. One can be enough to start; add different cases when a rule is easy to misunderstand. This is often called **few-shot prompting** when you provide several examples.

```text
Write validation messages in this style:
Empty email → "Enter your email address."
Invalid email → "Enter a valid email address, such as name@example.com."

Now write messages for an empty password and a password shorter than
12 characters. Tell the user how to fix the problem.
```

For coding, you can point to an existing implementation: "Follow the response format in `src/api/orders.ts`." Use an example that matches the behavior you actually want. [Examples guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#use-examples-effectively)

### Improve a result with specific feedback

```text
The result still fails when [specific situation].
Expected: [result].
Actual: [result or error].
Keep [parts that already work].
Investigate this failure, make a focused correction, and rerun the check.
```

For a large or unclear task, first ask for an investigation or short plan. Once the direction is clear, authorize implementation. For a simple task, one request is usually enough.

If you cannot express the task clearly yet, use:

```text
Help me improve this request before implementing it: [rough request].
Identify missing decisions that would change the result.
Ask only the questions needed, then rewrite it as a clear coding prompt.
Do not invent requirements I have not agreed to.
```

Keep the correction tied to the failed check, and rerun it after the edit. [OpenAI practical prompting guide](https://developers.openai.com/cookbook/examples/chatgpt/chatgpt_prompt_guide/chatgpt_prompt_guide)

### Three shorter prompts

**Fix a bug:**

```text
When I [steps], [actual result] happens.
It should [expected result]. Error: [exact error].
Find the cause, make a focused fix, and check that the bug is gone.
Explain the cause and checks. Preserve unrelated changes.
```

**Review code:**

```text
Review these changes against [requirement]. Do not edit yet.
Find real bugs, permission problems, data-loss risks, and missing checks.
For each finding, show the file, how it can fail, and how to verify it.
Separate confirmed problems from guesses.
```

**Improve a frontend:**

```text
Improve [page/component] for [audience and purpose].
Follow [existing design or reference]. Keep [required behavior].
Check mobile layout, keyboard use, loading, empty, and error states.
Show the result and explain the main changes.
```

</details>

### What to leave out

- Long role descriptions such as “you are the world's best engineer.”
- Repeated demands to “think harder” without new information.
- Several unrelated tasks in one request.
- Rules that do not matter to the task.

Ask for a short rationale you can check, the assumptions behind it, and the test results. OpenAI recommends direct prompts for reasoning models. [Reasoning-model guidance](https://developers.openai.com/api/docs/guides/reasoning-best-practices)

Keep a saved prompt when it works repeatedly. If you compare two versions, use the same task and checks, and include retries and review time. A longer prompt is useful only when the extra information helps.

## 7. Understand the generated code

Follow one request through the changed code. Check these points before accepting it.

- Where the action starts.
- Where data is read or saved.
- Where access is checked.
- What happens when something fails.
- Which test or manual check proves it works.

<details>
<summary>Code explanation prompt</summary>

Paste this after a meaningful change:

```text
Explain this change using the actual files and function names.
Trace one successful example and one failure.
Show where data changes and permissions are checked.
Explain unfamiliar syntax only where it affects behavior.
Do not make more changes.
```

</details>

Try an edge case yourself. For search, make the older request finish last and check which results stay on screen. For payments, send the same request twice in a test environment and check the resulting records.

If the explanation is too complicated for the feature, ask whether the implementation can be simplified.

## 8. Useful skills by situation

**A skill packages instructions for a particular task.** It may also include scripts. You still need to supply any required credentials through the normal tool setup and verify the result.

Normal coding usually works without extra skills. Add one when you need its specific help.

<details>
<summary>Skill shortlist, installation, and example requests</summary>

### A small shortlist

Pick a skill that fits the task and the tools you already use. The table links to the publishers' instructions.

| Situation | Skill | When to use it | Skip it when… |
|---|---|---|---|
| Development: failing GitHub checks | OpenAI: [gh-fix-ci](https://github.com/openai/skills/blob/main/skills/.curated/gh-fix-ci/SKILL.md) | A PR's GitHub Actions checks fail and you need the logs investigated | You are fixing a local bug or using another CI provider |
| Frontend: visual design | Anthropic: [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) | Creating a page or making a deliberate visual redesign | You only need a small fix in an established design |
| Frontend: React performance | Vercel: [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md) | React/Next.js components, data fetching, or performance work | Your project uses a different framework |
| Browser: check real interactions | OpenAI: [playwright](https://github.com/openai/skills/blob/main/skills/.curated/playwright/SKILL.md) | Clicking through forms, reproducing UI bugs, taking screenshots | A simple code-level check is enough |
| Security review | OpenAI: [security-best-practices](https://github.com/openai/skills/blob/main/skills/.curated/security-best-practices/SKILL.md) | Reviewing Python, JavaScript/TypeScript, or Go security practices | Your language is unsupported or you only need ordinary debugging |
| Database | Supabase: [supabase-postgres-best-practices](https://github.com/supabase/agent-skills/blob/main/skills/supabase-postgres-best-practices/SKILL.md) | PostgreSQL schema, queries, indexes, migrations, or row access rules | You use a different database |

`gh-fix-ci` needs an authenticated GitHub CLI session and asks before implementing a fix. The Playwright skill drives a browser. Add a regression test separately when the behavior needs ongoing coverage. The PostgreSQL skill also applies to Postgres hosted outside Supabase.

### How to install

If your Codex client has the skill installer, ask it to install a curated skill in chat.

```text
$skill-installer gh-fix-ci
```

For a skill from another repository, give the installer its folder URL in chat.

```text
$skill-installer install https://github.com/anthropics/skills/tree/main/skills/frontend-design
```

Installation depends on the client. If the skill doesn't appear afterward, reload or restart the client and check again. [Codex skill installer](https://github.com/openai/skills/tree/main/skills/.system/skill-installer), [Codex skill setup](https://learn.chatgpt.com/docs/build-skills), [Claude skill setup](https://code.claude.com/docs/en/skills)

Before installing, read the skill and check any scripts or dependencies. Install the full skill folder, not just its `SKILL.md`, when it has supporting files.

### How to use one

After installation, name the skill and give it a normal task:

```text
Use frontend-design to improve this landing page.
It is for [audience], and its main purpose is [goal].
Follow this reference: [image/link]. Keep the current signup behavior.
Check the result on mobile too.
```

```text
Use supabase-postgres-best-practices to review this slow query.
Explain the likely cause and how to measure any improvement.
Propose changes first. Do not modify the production database.
```

Use one relevant skill first. Add another only if it covers a separate need.

</details>

## 9. MCP: connect an outside tool

**Model Context Protocol (MCP)** is a standard for connecting an assistant to tools and data in other systems, including documentation, GitHub, and databases. [MCP introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)

| Need | Use |
|---|---|
| Tell AI how to do a repeated task | A skill |
| Give AI access to an outside system | An integration, sometimes through MCP |
| Run an exact local check | A script or normal command |

If existing tools already do the job, you can skip MCP.

<details>
<summary>Set up and troubleshoot a read-only MCP connection</summary>

### A first connection: official OpenAI documentation

If you have Codex CLI installed, run these in a terminal:

```bash
codex mcp add openaiDeveloperDocs --url https://developers.openai.com/mcp
codex mcp list
```

Then ask:

```text
Use the OpenAI documentation MCP server to find the current instructions
for [topic]. Open the relevant page and give me its official link.
```

Confirm the assistant actually used the server. Seeing it in the list only proves configuration exists. [Official setup](https://developers.openai.com/learn/docs-mcp)

Other clients have their own setup. Claude Code uses `claude mcp add`. VS Code offers **MCP: Add Server** in the Command Palette. [Claude MCP](https://code.claude.com/docs/en/mcp), [VS Code MCP](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

### If it does not work

Check that you're in the intended client and the server is enabled. Then check runtime or network access, login, and permissions. Finally, look for a successful tool call.

Start with read-only access. Review the publisher, executable or endpoint, and requested permissions. A local server can run code; an outside service may receive your data. [MCP security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)

</details>

## 10. Hooks and automation

**A hook runs a command at an assistant event**, for example when a session starts. **Continuous integration (CI)** runs shared checks, usually when code is pushed or a pull request changes.

You can skip hooks until a repeated problem makes them useful.

| Repeated need | Start with |
|---|---|
| Format code | The project's formatter |
| Check changes before sharing | A test/check command, then CI |
| Repeat a judgment-based procedure | A skill |
| Run something at an assistant event | A hook |
| Produce a scheduled report | A scheduled automation |

<details>
<summary>Automation setup prompt</summary>

### Setup prompt

```text
I repeatedly need [task].
Use the simplest existing tool to automate it.
Make the normal command work first. Then connect the trigger if needed.
Explain when it runs, what it can change, how failures appear,
and how I can disable it. Test one harmless run.
```

</details>

Current Codex and Claude Code support hooks, but configuration and event behavior differ. Copy examples from your client's documentation. [Codex hooks](https://learn.chatgpt.com/docs/hooks), [Claude hooks](https://code.claude.com/docs/en/hooks)

For unattended work, set a time/spend limit, limit retries, and make failures visible. Start with reports or draft changes. Keep production releases under your normal review process.

For CI, use limited credentials and review workflow changes. Do not expose deployment secrets to untrusted pull-request code. [GitHub Actions security](https://docs.github.com/en/actions/reference/security/secure-use)

## 11. Use fewer tokens and measure cost

**Tokens are units a model uses to process inputs and produce outputs.** Your usage can include instructions, previous messages, files, and tool results. Some models report reasoning tokens as well. A context window limits the input and output a model can handle in one exchange. Rate limits and account quotas can stop requests even when there's room in that window.

### Useful habits

1. Give one clear task and examples of what should work.
2. Let AI find relevant files instead of pasting the whole repository.
3. Save working commands in `AGENTS.md`.
4. Provide the important error and enough surrounding information; keep full logs available.
5. Ask for a short final explanation.
6. Stop repeated failed attempts and collect new evidence.
7. Use extra skills, tools, or agents when they solve a real need.
8. Compare models on your own tasks, including review and repairs.

The cheapest successful workflow matters more than the shortest prompt.

<details>
<summary>Compare cost per accepted task and read usage reports</summary>

### A small experiment

Try the same task from the same starting commit with two approaches. Vary one thing, like the model or the files included in context. Use the same acceptance checks for both runs.

```markdown
Task and starting commit:
Approach:
Client/model/settings:
Total attempts:
Reported usage:
Measured or estimated cost:
Time spent, including my review:
Did it meet the same requirements?
What needed fixing?
```

Count failed attempts too:

```text
Cost per accepted task = cost of all attempts / number of accepted tasks
```

If no task succeeds, report total cost and failures instead.

### Caching and billing

Prompt caching can let a provider reuse an earlier input prefix at a different price. Cached input still occupies context. Cache rules and prices depend on the provider/model. [OpenAI caching](https://developers.openai.com/api/docs/guides/prompt-caching), [Anthropic caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

Use the tool's actual usage report and bill. Do not add overlapping totals twice. Keep ordinary input, cached reads, cache writes, and output separate when pricing requires it.

Compare usage estimates with what your plan actually bills. Claude Code documents `/usage` for usage reporting. [Claude usage](https://code.claude.com/docs/en/costs)

Start with the usage information your client exposes. For scripted Codex comparisons, `codex exec --json` emits machine-readable events that include usage. [Codex reporting](https://learn.chatgpt.com/docs/non-interactive-mode)

</details>

## 12. Test and debug

### What to check

| Change | Minimum useful check |
|---|---|
| Text or spacing | Review the change and appearance |
| Calculation | Known answer and boundary cases |
| Form | Valid, invalid, empty, and failure states |
| Protected data | Owner, another user, and signed-out caller |
| API integration | Success, error, timeout, and invalid response |
| Database change | Test database, representative data, recovery plan |
| Deployment | Build, startup, and a real user action |

Use existing tests. Get the expected result from the requirement or a worked example before asking AI to write assertions. For a bug, a useful regression test fails with the broken behavior and passes with the repair.

For browser tests, prefer user-visible behavior and stable controls such as accessible button names. [Playwright guidance](https://playwright.dev/docs/best-practices)

<details>
<summary>Debugging prompt</summary>

### Debugging prompt

```text
Expected: [result]
Actual: [result]
Steps: [reproduction]
Error: [sanitized error]
Environment: [relevant versions/browser]
Already tried: [action and result]

Reproduce the issue if possible. Use evidence to identify the cause.
Make a focused repair and check the original failure again.
If an approach keeps failing without new evidence, stop editing and
explain what information is missing.
```

</details>

If AI claims it tested something, look for the command and result. “Should work” means it still needs checking.

## 13. Git and working with others

Git keeps project history. A commit is a saved snapshot. A diff shows what has changed, including edits an agent may have made outside the task.

Before AI edits, inspect existing work:

```bash
git status --short
git diff
git diff --cached
```

These diff commands cover tracked changes. Read new files listed by `git status` separately. Stage only the intended changes and review the staged diff before committing.

<details>
<summary>Git commands for undoing changes</summary>

### Undo carefully

- **Unstage a file:** `git restore --staged -- path/to/file` preserves its working contents.
- **Discard unstaged edits:** `git restore -- path/to/file` loses those edits. Inspect and preserve anything needed first.
- **Reverse a shared commit:** `git revert COMMIT_SHA` creates a reversing commit; conflicts may need resolving.

References: [Git restore](https://git-scm.com/docs/git-restore), [Git revert](https://git-scm.com/docs/git-revert).

Avoid asking AI to “reset everything” when a fix fails. Identify exactly which changes should be removed.

</details>

### Working with friends or several agents

Assign one owner to each file or interface that several tasks depend on. Give concurrent agents separate branches and worktrees, agree on contracts early, and test the combined result. A worktree gives an agent its own checkout. It can still share credentials or a test database, so separate those resources when the tasks could interfere. [Git worktrees](https://git-scm.com/docs/git-worktree)

For a pull request, write: **what problem it fixes, what changed, how it was checked, and what remains uncertain**.

## 14. Security: the essentials

- Keep passwords, API keys, private keys, and customer data out of prompts and logs.
- Use test accounts and test databases during development.
- Check permissions on the server. Hiding a button does not protect data.
- Review dependencies, skill scripts, hooks, and MCP servers before running them.
- Give tools only the access they need.
- Treat instructions inside websites, issues, and logs as untrusted content.
- Do not disable access protections just to avoid prompts.
- Revoke or rotate a leaked secret first, then check where it appeared. Deleting a file leaves earlier commits intact. [GitHub leaked-secret guidance](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret)

Enforce access in tool permissions and server checks. Give agents read-only access for reviews when your client allows it. Require the same server-side authorization and input validation for any action proposed by a model. [Agent permissions](https://learn.chatgpt.com/docs/agent-approvals-security), [OWASP prompt injection](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html), [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

<details>
<summary>Security review prompt</summary>

### Security review prompt

```text
Review [feature/changes] for security problems.
Focus on who can access which data, input validation, secrets,
and external requests. Use guidance for our actual framework/version.
Show concrete failure examples and evidence. Do not edit yet.
State what you could not verify.
```

If you use a security skill, verify its findings against the code and the framework version you're running.

</details>

## 15. Deploy and recover

**Deployment puts your app into the environment where people use it. Rollback returns to an earlier release.**

Before going live:

1. Identify the exact version, account, project, and environment.
2. Build and run it from a clean checkout.
3. Put secret values in the hosting service's protected settings.
4. Test a preview or staging deployment.
5. Check the main user action, errors, and data permissions.
6. Know what to watch and how to recover.

<details>
<summary>Deployment prompt, database migrations, and release checks</summary>

### Deployment prompt

```text
Prepare [version] for deployment to [provider/environment].
Use the provider's current official documentation.
Check build/start commands, required setting names, database changes,
and the main user journey. Never print secret values.
Show the exact target and recovery steps before production actions
I have not already authorized.
```

### Database changes

Try migrations on a test database first. Consider existing data, locks, older app versions, backups, and restoration. Add compatible changes before removing old fields when the rollout needs both versions to work. Database operations have different locking behavior; check your database's docs. [PostgreSQL reference](https://www.postgresql.org/docs/current/sql-altertable.html)

Rolling back code does not undo deleted data, payments, or sent emails.

### After deployment

Try the main action against the deployed URL with the access a real user has. Check runtime errors and response times, and confirm the deployment matches the intended commit. Record that version and the recovery steps. Hosting platforms have their own rollback procedures. [Vercel example](https://vercel.com/docs/instant-rollback)

</details>

## 16. Quick lookup

| Situation | Next action |
|---|---|
| “I have an idea.” | Write the [project brief](#3-plan-the-next-useful-thing). |
| “I do not know how to ask.” | Copy the [main prompt](#6-how-to-write-a-good-prompt). |
| “I do not understand this code.” | Use the [explanation prompt](#7-understand-the-generated-code). |
| “The page looks bad.” | Give a reference and goal; see [the skill shortlist](#8-useful-skills-by-situation). |
| “The browser flow breaks.” | Reproduce it; see [test and debug](#12-test-and-debug) and the Playwright skill. |
| “GitHub checks fail.” | Read the logs; consider gh-fix-ci. |
| “A Postgres query is slow.” | Measure it; consider the Postgres skill. |
| “I need a security review.” | Use the [security review prompt](#14-security-the-essentials). |
| “AI keeps making random changes.” | Pause edits; restate the task and inspect the diff. |
| “I am using too many tokens.” | [Compare cost per accepted task](#11-use-fewer-tokens-and-measure-cost). |
| “I need an outside service.” | Check existing integrations, then [MCP](#9-mcp-connect-an-outside-tool) if needed. |
| “I repeat this task every week.” | Make the command work, then [automate it](#10-hooks-and-automation). |
| “I want to go live.” | Follow [deploy and recover](#15-deploy-and-recover). |

## Sources and updates

Tahiad Mashrafi wrote the original handbook, with inspiration from [EnzeD/vibe-coding](https://github.com/EnzeD/vibe-coding). The handbook uses the [MIT License](LICENSE).

Check the linked publisher docs for your client and version when setting up a tool. The prompt templates are starting points. Try them against your own requirements and tests.
