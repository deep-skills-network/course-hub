# Opening your private repositories

Most course repositories are private. This page takes you, step by step, from "I was told I have access" to a working copy on your own laptop, on **Windows** or **Mac**. It takes about 20 minutes the first time, and you only do it once.

Two things to know before you start:

- **Access is given to your GitHub account, not to a password or link.** You always sign in as yourself, with the GitHub account whose username you sent us. Nobody needs the mentor's or another learner's login.
- **You receive two kinds of invitation, and you must accept both.** Most "I can't see it" problems are one of them still waiting.

| Invitation | What it gives you | How it arrives |
|---|---|---|
| **To join the `deep-skills-network` organization** (through your cohort team) | Your cohort hub (`<cohort>-hub`), the handbook `ai-engineering-handbook`, `kesari-logistics-build`, `knowledge-assistant-build` and `rag-design-track` | One email: "invited you to join the deep-skills-network organization" |
| **To collaborate on a repository** | Each of your own copies (`p1-…`, `p2-…`, `capstone-…`, `m01-…`, `m02-…` and later modules as they're released) | One email per repository: "invited you to collaborate on …" |

Some learners also received a separate repository invitation for `knowledge-assistant-build`. If you have one, accept it as well; it gives the same access as the team.

`<cohort>` is the ID in your invitation and `<your-username>` is your GitHub username. For example, `asha-dev` in cohort `cohort-2027-01` has `cohort-2027-01-hub` and `m01-cohort-2027-01-asha-dev`. The [repository map](../repos.md#your-browsing-path) lists every repository you'll use, in order.

**Invitations expire after 7 days.** If one has expired, ask for a new one: write to support@sanjaynegi.in or post in your batch's WhatsApp group, with your GitHub username.

---

## Part 1: In the browser (Windows and Mac are the same)

### Step 1. Sign in to the right GitHub account
1. Open [github.com](https://github.com) and click **Sign in**.
2. Sign in with the account whose username you sent us.
3. Click your profile picture (top right) and check the username shown at the top of the menu. If it's a different account (for example your work account), click **Sign out** and sign in again with the right one.

### Step 2. Accept the organization invitation
1. Open this address in the same browser:
   `https://github.com/orgs/deep-skills-network/invitation`
2. Click **Join deep-skills-network**.
3. If the page says there's no invitation, you've either accepted it already (go on to step 3) or it has expired (ask for a new one, as above).

You can also accept from the email: open it, click **Join @deep-skills-network**, and sign in if asked.

### Step 3. Accept each repository invitation
1. Open each invitation email from GitHub ("invited you to collaborate on …") and click **View invitation**.
2. Check that the repository name is one of yours, then click **Accept invitation**.
3. Repeat for every repository email.

Can't find the emails? GitHub sends them to the primary email of your GitHub account, so check that inbox and its spam folder. You can also open a repository's invitation page directly, replacing `REPO-NAME`:
`https://github.com/deep-skills-network/REPO-NAME/invitations`

Or list every pending repository invitation from the command line (after Part 2, step 3):

```
gh api user/repository_invitations --jq ".[].html_url"
```

Each line it prints is an invitation page: open it and click **Accept invitation**. No output means none are waiting.

### Step 4. See every repository you can open
Open the organization's repository list while signed in:

[github.com/orgs/deep-skills-network/repositories](https://github.com/orgs/deep-skills-network/repositories)

Private repositories you can open appear there with a **Private** label. Type your username in **Find a repository** to show only your own copies.

Do **not** use **Your repositories** in your profile menu for this: it lists only repositories that your own account owns, and the course repositories are owned by the organization.

### Step 5. Open a repository
Click its name in the list, or open its address directly, for example `https://github.com/deep-skills-network/m01-cohort-2027-01-asha-dev`.

**If you see GitHub's "404 This is not the web page you are looking for":** GitHub shows the same 404 page for a private repository you can't open as for one that doesn't exist. Check, in this order:
1. You're signed in, as the right account (step 1).
2. You accepted both kinds of invitation (steps 2 and 3).
3. The name is spelled exactly right, with your username in lowercase.
4. The module has been released. Module copies are created only when each module opens.

Still 404? Write to support@sanjaynegi.in with your GitHub username and the repository name.

---

## Part 2: On the command line

You'll clone (download) your repositories to work on them. We use the **GitHub CLI** (`gh`) to sign in, because it opens your browser, works the same on Windows and Mac, and means you never type a password into the terminal.

**Where to type the commands:**
- **Windows:** open **PowerShell** (press the Windows key, type `PowerShell`, press Enter). Git Bash also works.
- **Mac:** open **Terminal** (press Cmd+Space, type `Terminal`, press Enter).

The commands are the same on both unless a step says otherwise.

### Step 1. Check that Git is installed

```
git --version
```

You should see something like `git version 2.47.1`. Any 2.x version is fine. If you see an error instead, install Git:

- **Windows:** run this in PowerShell, then close and reopen PowerShell:
  ```
  winget install --id Git.Git -e --source winget
  ```
  Or download the installer from [git-scm.com/downloads](https://git-scm.com/downloads) and accept the default options.
- **Mac:** run `xcode-select --install` and click **Install** in the window that opens. If you use Homebrew, `brew install git` works too.

### Step 2. Install the GitHub CLI

- **Windows:**
  ```
  winget install --id GitHub.cli
  ```
  Then close and reopen PowerShell.
- **Mac** (needs [Homebrew](https://brew.sh)):
  ```
  brew install gh
  ```

Other ways to install, for both systems, are on [cli.github.com](https://cli.github.com). Check it worked:

```
gh --version
```

### Step 3. Sign in and connect Git to that sign-in

```
gh auth login
```

Answer the questions with the arrow keys and Enter (the wording can differ slightly between versions):

| Question | Choose |
|---|---|
| Where do you use GitHub? | **GitHub.com** |
| What is your preferred protocol for Git operations? | **HTTPS** |
| Authenticate Git with your GitHub credentials? | **Yes** |
| How would you like to authenticate GitHub CLI? | **Login with a web browser** |

It shows a one-time code. Press Enter, your browser opens, paste the code, and click **Authorize**. Make sure the browser is signed in to the right account (Part 1, step 1).

Then run this, so Git uses the same sign-in (it's safe to run even if the login already did it):

```
gh auth setup-git
```

Check which account you're signed in as:

```
gh auth status
```

It should say `Logged in to github.com account <your-username>`.

### Step 4. List the private repositories you can open

```
gh repo list deep-skills-network --visibility private
```

This lists the organization's private repositories that your account can open. To see every private repository you have access to anywhere on GitHub, including ones you were added to one by one:

```
gh api "user/repos?visibility=private&affiliation=collaborator,organization_member&per_page=100" --jq ".[].full_name"
```

Copy it exactly as shown, including the quotes; it works as written in PowerShell, Git Bash and the Mac Terminal. If a repository you expect is missing, go back to Part 1, steps 2 and 3.

### Step 5. Test access before you clone

Replace `REPO-NAME` with the repository's name:

```
git ls-remote https://github.com/deep-skills-network/REPO-NAME.git
```

If you have access, it prints a few lines ending in names like `refs/heads/main`. If it prints `Repository not found`, see "Common problems" below.

### Step 6. Make a folder for the course and clone

- **Windows:**
  ```
  mkdir C:\projects
  cd C:\projects
  ```
- **Mac:**
  ```
  mkdir -p ~/projects
  cd ~/projects
  ```

(If the folder already exists, `mkdir` says so; that's fine.) Then, on both:

```
git clone https://github.com/deep-skills-network/REPO-NAME.git
cd REPO-NAME
```

You can copy the exact address from the repository page on GitHub: click the green **Code** button, choose **HTTPS**, and click the copy icon.

### Step 7. Check the clone

```
git status
git remote -v
```

You should see `On branch main` and `nothing to commit, working tree clean`, and two lines starting `origin  https://github.com/deep-skills-network/REPO-NAME.git`. You're done: open the repository's README for what to do next.

### Coming back later

You don't clone again. Go to the folder and get the latest changes:

- **Windows:** `cd C:\projects\REPO-NAME`
- **Mac:** `cd ~/projects/REPO-NAME`

```
git pull
```

---

## Common problems

| What you see | What it means and what to do |
|---|---|
| Browser: GitHub's **404** page | You can't open it yet as this account. Go through the four checks in Part 1, step 5 |
| `remote: Repository not found.` and `fatal: repository ... not found` | Git is signed in as an account without access, or an invitation isn't accepted yet, or the name is wrong. Run `gh auth status` to see the account, then check Part 1, steps 2 and 3 |
| `Permission denied (publickey)` | You used an SSH address (`git@github.com:...`). Use the HTTPS address, `https://github.com/deep-skills-network/REPO-NAME.git`, as in Part 2 |
| Git asks for a username and password | Don't type your GitHub password: GitHub doesn't accept it on the command line. Press Ctrl+C, run `gh auth login` and `gh auth setup-git` (Part 2, step 3), then try again |
| `gh` or `git` "is not recognized" (Windows) or "command not found" (Mac) | Close and reopen PowerShell or Terminal after installing. On Windows, if it persists, restart the laptop |
| The invitation page says it's expired or not found | Invitations expire after 7 days. Ask for a new one: support@sanjaynegi.in or your batch's WhatsApp group |
| The repository works in the browser but not in Git | Git is signed in as a different account from your browser. Follow "Signed in as the wrong account" below |

### Signed in as the wrong account

This happens when you have more than one GitHub account, for example a work one. Your browser and Git can be signed in as different accounts.

1. Sign the CLI out and back in as the right account:
   ```
   gh auth logout
   gh auth login
   gh auth setup-git
   ```
   Before you authorize in the browser, check that the browser is signed in as the right account too.
2. If Git still uses the old account, remove the login your system has saved for github.com:
   - **Windows:** press the Windows key, type `Credential Manager` and open it. Click **Windows Credentials**. Under **Generic Credentials**, find each entry starting `git:https://github.com`, click it, then click **Remove**.
   - **Mac:** open **Keychain Access** (Cmd+Space, type `Keychain Access`). Type `github.com` in the search box, select each entry of kind **Internet password**, and press Delete.
3. Run `git ls-remote` (Part 2, step 5) again. It should now work.

## Do and don't

**Do**
- Sign in with your own GitHub account, the one whose username you sent us.
- Accept both kinds of invitation within 7 days.
- Use the HTTPS address when cloning, unless you already use SSH keys with GitHub.

**Don't**
- Don't share your GitHub login, or use someone else's.
- Don't copy or share the contents of private course repositories outside the course. Lab repositories stay private so solutions don't circulate; [the assessment policy](../assessments/policy.md) has the rules.
- Don't make any of your course repositories public. After the course you may copy your capstone to your own account for your portfolio, as [repos.md](../repos.md#how-learner-access-works) explains.

Still stuck after all this? Write to support@sanjaynegi.in with your GitHub username, the repository name and the exact message you see. Cohort learners can also ask in their batch's WhatsApp group.
