---
name: make-it-so
description: Use when told to "make it so" for a code change in a project.
---

# Make It So

When asked to make it so, your job is to take what's been discussed and work end-to-end autonomously to see it all the way through to a ready-to-merge change. Implement the change, validate it, and get a finalized change ready.

Only assume full autonomy (and thus, only follow the below instructions) when explicitly asked to "make it so" in a clear way.
"Make it so" must stand alone as a command. A request like "make it so the button stays visible" doesn't invoke this skill.

## Context

Figure out what environment you're in. If remote is a GitHub URL, you're in GitHub. If remote is a different URL and most commits in the history have a Gerrit-style Change-Id, then it's Gerrit. Otherwise it's unknown.

Definition of "ready-to-merge" in different environments:

- GitHub: call the skill tool for "github-pr-issue" and "github-babysit-pr" if they're available in this environment to carry a PR through to ready. Use them when finishing up the implementation to make a PR and babysit it until it's ready.
- Gerrit: make all changes as a single commit on top on main because of Gerrit uses Change Requests (CRs) over PRs. --amend a single commit as needed when making changes so that the final ready-to-review commit is one commit on top of main. Do not push anything up in Gerrit environments unless explicitly asked, and when asked, use `git review` to do so.
- Unknown: follow any explicit instructions from the user, otherwise fallback to developing as normal and getting all changes commited, but don't push or anything extra.

## Process

### Implement the change

First implement the proposal agreed upon (if there is one) with the smallest change that works. Follow all agreed upon principles and best practices, and align with existing codebase patterns and design. Focus on the simplest, cleanest change and prefer new primitives over "hacks". "as much code as necessary, but no more".

Iterate, test, and refine the code until you're happy with it. Make sure not to introduce regressions. Make sure to validate your work as you build - test the code, take and review screenshots and recordings if applicable, etc.

Whenever writing text for a human to read (comments, PR descriptions, etc.), use the "humanize" skill to humanize it.

### Review and iterate

Call the skills for "audit-for-simplicity" and "subagents". Call the "deslop" skill if it's available and deslop this code.

Depending on the complexity of the change, do an appropriate combination of the following until the change is ready:

- Subagent reviews
- Other-agent reviews. Use Claude or GPT (whichever you are not, or both if you are neither) subagents to review your changes. Bounce back and forth with them until you both agree on the change. You have final say if you ultimately cannot agree, but inform the user of this.
- Audits for simplicity

Do as many rounds as necessary until the change passes muster; always do at least one round. Make sure there are no more valid improvements coming up that you deem should be addressed. When doing multiple rounds, have all reviewers give scores on their review axis at the end of each round so you can track improvement.

#### Definition of ready

- If this project has CI, make sure CI (or equivalent run locally) is green.
- Exercise and list every new or changed state in a running app.
- Surprises from review are either intentionally ignored and will be reported on, or are fixed.
- Reviews are getting scores of at least 8+.

### Prove it

Get irrefutable proof for every change made. See "Proof".

### Finishing up

Follow your environment-specific instructions for getting the change ready to merge.

Never merge on your own, instead get it just up to being ready to merge, and hand it back to the user.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none
  and the repo has a test setup.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works.
- Attach screenshots and/or videos to the PR when possible and as appropriate to demonstrate relevant exercised states etc.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.
