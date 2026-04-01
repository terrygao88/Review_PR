# PR Review Workflow

A step-by-step workflow for reviewing PRs when you are not familiar with the context or underlying technology.

---

## Step 0: Estimate Complexity (2 min)

Before diving in, quickly assess the scope of the PR to decide which path to follow.

- Look at the PR file list and diff stat (number of files changed, lines added/removed)
- **Simple PR** (< 5 files, single concern) --> follow the [Short Path](#short-path-30-min)
- **Complex PR** (many files, multiple concerns, unfamiliar tech) --> follow the [Full Path](#full-path-30-min)

---

## Short Path (~30 min)

For small, focused PRs where you can read all the changes directly.

### Step 1: Read the PR Description (3 min)

- Read the title, description, and any linked issues or tickets
- Write down in **one sentence** what the PR is trying to do
- If you cannot summarize it, stop and leave a comment asking the author to clarify before proceeding

### Step 2: Run the PR Review Report Skill (3 min)

- Generate the PR review report
- **Do not read everything.** Focus only on:
  - Anything flagged as a **bug** or **potential breaking change**
  - Security concerns
  - Missing test coverage for core logic
- Ignore style nits, minor suggestions, and nice-to-haves

### Step 3: Read the Diff Directly (10 min)

- With few files, you can read through all the changes without the file-by-file skill
- As you read, ask yourself:
  - What happens if the input is empty, null, or unexpected?
  - What happens if this fails (network, disk, permissions)?
  - Does the change match what the PR description says it does?

### Step 4: Write Your Review (10 min)

- Follow the [Writing Your Review](#writing-your-review) section below

---

## Full Path (30+ min)

For larger or more complex PRs where you need to prioritize which files to focus on.

### Step 1: Read the PR Description (5 min)

- Read the title, description, and any linked issues or tickets
- Read any existing conversation or comments on the PR
- Write down in **one sentence** what the PR is trying to do
- If you cannot summarize it, stop and leave a comment asking the author to clarify before proceeding

### Step 2: Run the PR Review Report Skill (5 min)

- Generate the PR review report
- **Do not read everything.** Focus only on:
  - Anything flagged as a **bug** or **potential breaking change**
  - Security concerns
  - Missing test coverage for core logic
- Ignore style nits, minor suggestions, and nice-to-haves

### Step 3: Identify Core Files (5 min)

The goal is to narrow down to **3-5 key files** that contain the core logic change.

- From the PR review report, note which files are mentioned in bug or breaking change sections -- **these are your core files**
- From the file list, filter by:
  - Files with the **most lines changed**
  - Files that are **not** tests, configs, or auto-generated
- If you still cannot determine which files are core, ask the author: *"Which files contain the core logic change?"*

### Step 4: Run the File-by-File Skill on Core Files Only (10 min)

- Run the file-by-file skill **only on the core files** identified in Step 3
- Skip this step entirely if:
  - You could not narrow down which files matter
  - The core files are already clear enough from the PR review report

### Step 5: Learn the Technology (10 min, only if needed)

- Only do this if the file-by-file output uses a pattern or API you do not recognize
- Search for **that specific function or method** in the official docs -- do not try to learn the whole framework
- Goal: just enough to answer *"Is this being used correctly?"*
- If after 10 minutes you still cannot evaluate it, note it as a limitation in your review and move on

### Step 6: Form Your Opinion (10 min)

- For each bug or concern from Steps 2 and 4, ask yourself:
  - **Is this actually a problem?** Or is the tool being overly cautious?
  - **Can I verify it** by reading the surrounding code?
  - **Is there a test that covers this case?**
- Drop anything you cannot substantiate -- only keep findings you can explain in your own words

### Step 7: Write Your Review (15 min)

- Follow the [Writing Your Review](#writing-your-review) section below

---

## Writing Your Review

This applies to both the short and full paths.

### Summary Comment

Leave a top-level comment on the PR that includes:

1. **One line** on what you understand the PR does (confirms alignment with the author)
2. **Key concerns** -- bugs, missing edge cases, with file and line references
3. **Questions** you have (marked clearly as questions, not blockers)
4. **Your confidence level** -- e.g., *"I reviewed the logic flow but cannot evaluate the [framework]-specific parts"*

### Inline Comments

- Leave comments directly on specific lines for concrete issues
- **Label each comment** with one of:
  - **bug** -- something that will or could break
  - **question** -- something you want to understand, not a blocker
  - **nit** -- style or naming, explicitly optional

---

## Quick Reference: Time Budget

### Simple PR (~30 min)

| Step | Time | Purpose |
|------|------|---------|
| Read PR description | 3 min | Understand intent |
| PR review report | 3 min | Find important bugs |
| Read the diff | 10 min | Review all changes directly |
| Write your review | 10 min | Deliver feedback |

### Complex PR (30+ min)

| Step | Time | Purpose |
|------|------|---------|
| Read PR description | 5 min | Understand intent |
| PR review report | 5 min | Find important bugs |
| Identify core files | 5 min | Focus your effort |
| File-by-file on core files | 10 min | Deep dive on key changes |
| Learn the tech (if needed) | 10 min | Just enough to evaluate |
| Form your opinion | 10 min | Filter signal from noise |
| Write your review | 15 min | Deliver feedback |
