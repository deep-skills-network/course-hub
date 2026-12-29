# If you're stuck

You can get through every lab on your own. When something doesn't work, go down this list in order; most problems are solved by step 3.

1. **The lab's README.** Re-read its "You're done when" lines and open its hints, one at a time.
2. **The Feedback check on your pull request.** Open the **Checks** tab (or **Actions**), click the failed step and read the first error. Public test failures say which rule you missed.
3. **The grader's comment.** It shows how many public and hidden tests passed. Hidden tests check the same behaviour as the "You're done when" lines, on inputs you haven't seen.
4. **The "If you're stuck" table in the repository's README**, then the table below.
5. **Still stuck?** Ask on the learning platform, or write to the support address on [sanjaynegi.in](https://sanjaynegi.in). If you think the lab itself is wrong, [open a lab issue](https://github.com/deep-skills-network/course-hub/issues/new/choose): this repository is public, so describe the problem without pasting your solution code or any keys. Cohort learners can also ask in their batch's WhatsApp group.

## Submitting and getting graded

These rules are the same in every lab repository.

- **One lab per pull request.** Do each lab on its own branch from an up-to-date `main`, and open a pull request into your repository's `main`. The pull request should change files inside one lab's folder (`labs/<lab-folder>/`) only. The grader works out which lab you submitted from the files you changed, so a pull request that changes two lab folders, or none, isn't graded, and no comment tells you so. The title doesn't matter.
- **To submit, add the label `submit`.** The grader checks every 4 hours and comments **Passed** or **Not yet** on your pull request.
- **To resubmit, push a fix to the same pull request.** It's graded again at the new commit. You don't need to remove or re-add the label.
- **Once it has passed, merge the pull request** into your `main`, then start the next lab from `main`.

## Common problems

| Symptom | What to do |
|---|---|
| You can't see the program under COURSES after signing in | Sign in with the phone number you enrolled with. If it still doesn't show, write to the support address on [sanjaynegi.in](https://sanjaynegi.in) |
| The GitHub invitation link says it's expired | Invitations expire after 7 days. Ask for a new one the same way you sent your GitHub username |
| You accepted the invitation but can't see your repositories | Open the `deep-skills-network` organization page while signed in to the GitHub account whose username you sent. There are two kinds of invitation to accept; [Opening your private repositories](private-repo-access.md) walks you through both, in the browser and on the command line |
| No `submit` label in your repository | Create it: **Issues → Labels → New label**, named `submit` |
| No grader comment after 5 hours | Check that the pull request is open, has the `submit` label, and changes files in one lab folder only. Then push a new commit to it |
| "Grading did not finish" comment | Push a fix (or an empty commit: `git commit --allow-empty -m retry && git push`). If it happens twice, open a lab issue |
| Feedback check never starts, or stays queued | The organization may have used its GitHub Actions minutes for the month. Run the tests locally with the command in the lab's README; the grader still grades your submission |
| Tests show "skipped" | A tool the test needs (often Docker) isn't running where you ran them. In the dev container you should see no skipped tests; rebuild the container if you do |
| The dev container fails to build | Run **Dev Containers: Rebuild Container** from the VS Code command palette. Check Docker Desktop is running and has at least 8 GB of memory |
| A codespace is slow or runs out of space | Create it with 4 cores. Delete codespaces you no longer use; stopped codespaces still count against your storage |
| `Connection refused` when a lab calls the local model | Ollama isn't running, or isn't reachable from where your code runs. Start it (`ollama serve`, or open the Ollama app) and check `curl <base_url>/api/tags`, using the `base_url` in the repository's `config/models.yaml`. The repository README says how to reach it from a dev container |
| `COURSE_API_KEY` not set | Only needed for the optional hosted path. `.env` isn't loaded for you: use `uv run --env-file .env ...`, or `export COURSE_API_KEY=...` in the same terminal |
| AWS `ExpiredToken` | Your sign-in session expired. Run `aws sso login` (add `--use-device-code` in a codespace) |
| Terraform says a resource "already exists" | Terraform's state file was lost (often a deleted codespace). Delete the resource in the AWS console, or `terraform import` it, then apply again |
