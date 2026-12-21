# How we work at Renaissant

These rules apply to every Renaissant repo. They keep the history of each piece of work in one place, so either of us can pick it up.

## 1. Every piece of work starts as an issue

Bugs, features, questions and chores all get a GitHub issue before any code changes.

- Open it in the repo the work belongs to, using the **Bug** or **Feature** form.
- Talk about the work **in the issue's comments**, not by text or email. If a decision is made on a call, add a one-line comment saying what was decided.
- Give it labels (see below) and assign whoever is doing it.
- Every issue goes on the **Renaissant work** board. New issues are added for you; if one is missing, add it from the issue's side panel (Projects).

## 2. The board

There's one board for the whole org, covering every repo. It has four columns:

| Column | Means |
| --- | --- |
| **To do** | Agreed and ready, nobody has started |
| **In progress** | Someone is working on it (they're the assignee) |
| **In review** | A pull request is open and waiting for the other person |
| **Done** | Merged, or closed with a comment saying why |

Move your own cards. When you start work, move the card to In progress.

## 3. One branch per issue

Name the branch after the issue number and a few words:

    git checkout main
    git pull
    git checkout -b 42-split-shipment-picker

Commit as often as you like. Push the branch to GitHub at the end of every session, even when the work isn't finished.

## 4. Pull requests

When the work is ready:

1. Push the branch and open a pull request into `main`.
2. Write **`Closes #42`** in the description. That links the issue, and closes it automatically when the PR merges.
3. Ask the other person to review it. Move the card to **In review**.
4. The reviewer reads it, asks questions in the PR, and approves it.
5. **The author merges** once it's approved. Delete the branch afterwards (GitHub offers a button).

Nobody merges their own work without a review: the other person's, or the self-review below. The only exception is an urgent production fix. In that case, merge it, then ask for a review after the fact in the PR.

### Self-review (our standing rule)

We don't do independent reviews yet, and work still needs to go out. Until we decide otherwise, a PR can be merged without the other person's review if all of these are true:

1. **Same steps as always.** There's an issue, one branch for it, a PR that says `Closes #N`, and the tests pass.
2. **A second read.** Before merging, the PR gets an independent review by Claude (a fresh reviewer that didn't build the change), checked against its issue. The findings go in a comment on the PR. Fix each one or answer it in the PR.
3. **Tested.** Code changes are tried on DEV; settings changes on UAT, or on Prod with a backup and an undo.
4. **The author merges** and adds the `self-reviewed` label.

Release rules don't change: DEV, then UAT, then Prod, at quiet times, and settings changes stay opt-in.

This rule has no end date. When we start independent reviews, change this section in a PR, and decide then whether to go back over earlier `self-reviewed` PRs. Anything found becomes a new issue.

## 5. Labels

Every repo uses the same labels.

| Label | Use it for |
| --- | --- |
| `bug` | Something is broken |
| `feature` | New behaviour or an improvement |
| `question` | Needs an answer or decision before work can start |
| `chore` | Upkeep: settings, dependencies, scripts, clean-up |
| `urgent` | Affects production now, so drop other work |
| `blocked` | Waiting on someone outside (RJW, a customer, a vendor) |
| `self-reviewed` | Merged under the self-review rule (section 4) |

Each repo also has a label for each part of the code. In renaissant-scheduling those are `portal`, `calendar` and `shared`.

## 6. Things we never commit

- `.env` files, passwords, API keys or tokens. Put the variable names in `env.example` instead.
- Customer data exports and server backups.

If one gets pushed by mistake, tell the other person straight away. Treat the key as leaked and change it. Deleting the file isn't enough.
