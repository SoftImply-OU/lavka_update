# lavka_update: agent rules

Read [README.md](README.md) first.

<!-- BEGIN:work-process -->
## How work moves

One process for every SoftImply repo; the full text is [WORK-PROCESS.md](https://github.com/SoftImply-OU/softimply-internal-tools/blob/main/WORK-PROCESS.md).
This repo's board: https://github.com/orgs/SoftImply-OU/projects/31

1. **Every task of a plan is on the board**, opened in the same sitting as the plan. One issue = one pull request, and it
   says what "done" means. What turns up on the way becomes its own issue.
2. **One task at a time**: the top *Ready* one by priority → *In progress*. Start nothing else until it is merged or blocked.
3. **It closes through a pull request** from a fresh `origin/main`, `Closes #N` in the body, with tests and docs in it. Never push to `main`.
4. **No blocker: merge it yourself, without asking**, once every check is green:
   `gh pr checks N --watch --fail-fast && gh pr merge N --squash --delete-branch`.
   Never `--auto`: on our plan it merges before CI. No checks for this change: run them locally and say so.
   Then deploy if that is by hand, look at the result, and remove the branch.
5. **Blocker** (a decision, money, an account, a secret, a device, an outside party, risk to production data or a running service):
   move it to *Blocked*, label `blocked`, assign `ptunyk`, comment what is needed, **and tell Pavlo in your message**. Then take the next task.
<!-- END:work-process -->
