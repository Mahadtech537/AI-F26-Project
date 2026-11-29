# Task 02: Group Repository and Setup

Complete [Task 01](../Task01_GithubProfile/README.md) first.

| Part                        | Who                   | Form                                              |
| --------------------------- | --------------------- | ------------------------------------------------- |
| 02A: Group repository       | One student per group | [Submit 02A](https://forms.gle/MRPDnjndAhSDnaLE7) |
| 02B: Setup check and branch | Every student         | [Submit 02B](https://forms.gle/Nz6X3k7Ccy6XvB1d9) |

Steps 1 to 4 of Task 02B can be done at any time. Creating your branch (step 5) needs the repository from Task 02A.

## Task 02A: Group repository (one student per group)

Groups have 2 to 4 students. You do not need a project idea yet.

### 1. Create the repository

1. Sign in to GitHub and open <https://github.com/new>.
2. Set the name using the format below.
3. Choose **Public**.
4. Turn on **Add a README file**.
5. Click **Create repository**.

**Name format:** `AI-F26-Project-` followed by the last 3 digits of each member's roll number, smallest first, joined with hyphens.

Example: members ending in 031, 007 and 012 use `AI-F26-Project-007-012-031`

### 2. Add your group members as collaborators

1. In the repository, open **Settings > Collaborators**.
2. Click **Add people**, search for each member's GitHub username and send the invitation.
3. Each member must accept it, from their email or at `https://github.com/OWNER/REPOSITORY/invitations`.

### 3. Submit the 02A form

Select your roll number, tick your group members (not yourself) and paste the repository link. Registered students are removed from the list. A copy of the submission will be sent only to the person who submitted the form.

If someone is missing from the list, they have either not completed Task 01 or are already in a group. Contact your instructor.

## Task 02B: Setup check and branch (every student)

Use your own laptop where possible.

### 1. Install the software

| Software                                             | Windows                               | macOS                                    |
| ---------------------------------------------------- | ------------------------------------- | ---------------------------------------- |
| [Visual Studio Code](https://code.visualstudio.com/) | Run the installer                     | Move the app to Applications             |
| [Git](https://git-scm.com/downloads)                 | Run the installer (includes Git Bash) | Run `xcode-select --install` in Terminal |
| [Python 3](https://www.python.org/downloads/)        | Tick **Add python.exe to PATH**       | Run the installer                        |

Restart VS Code after installing.

### 2. Clone the lab repository and open the terminal in VS Code

1. Open VS Code and choose **Terminal > New Terminal**.
2. Windows: click the arrow beside the **+** icon and choose **Git Bash**. macOS: the default terminal is fine.
3. Set your Git identity once, using the email on your GitHub account:

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your-github-email@example.com"
```

4. Clone the [AiLabs repository](https://github.com/MussabPro/AiLabs) once and move into it:

```bash
git clone https://github.com/MussabPro/AiLabs.git
cd AiLabs
```

> **Stay up to date:** Whenever you work on a lab task, run `git pull` inside the `AiLabs` folder to get the latest updates and changes.

### 3. Run the setup check

All lab files (including `verify.sh`) are already inside the `AiLabs` repository you cloned — do not download anything separately.

In the VS Code terminal (inside your `AiLabs` folder), pull any latest changes and run the setup check after replacing the roll number and name. Keep the quotes.

```bash
git pull
bash "Tasks/Task02_GroupSetup/verify.sh" "YOUR-ROLL-NUMBER" "Your Full Name"
```

**Expected output** (yours will show your own details and versions):

![Sample output of the setup check](terminal-example.png)

Every line must be filled and the last result must say `ALL CHECKS PASSED`. If a line says `MISSING`, follow the hint and run the command again.

<details>
<summary>Prefer to run the commands yourself?</summary>

Replace the details in the first line. On macOS, use `python3` instead of `python`.

```bash
echo "Roll: YOUR-ROLL-NUMBER | Name: Your Full Name"
whoami
hostname
date
git --version
python --version
code --version
git config --global user.name
git config --global user.email
```

If `code` is not found on macOS, press Cmd + Shift + P in VS Code and run **Shell Command: Install 'code' command in PATH**.

</details>

### 4. Take one screenshot and submit

> **Make it readable:** before taking the screenshot, press **Ctrl** and **+** (macOS: **Cmd** and **+**) two or three times to enlarge VS Code and the terminal text. Drag the terminal taller so the whole output is visible. Ctrl/Cmd and **-** zooms out.

Capture the whole screen VS Code window and Windows Taskbar (Windows: **Win + Shift + S**, macOS: **Cmd + Shift + 4**). Upload **one image** to the [02B form](https://forms.gle/Nz6X3k7Ccy6XvB1d9) and select your roll number.

You can submit only once, and your roll number then leaves the list. Do not select anyone else's. If yours is missing and you have not submitted, contact your instructor.

### 5. Create your branch and profile file

Do this after your group's repository exists and you have accepted the invitation. Do not fork.

Your branch name is `firstname-code`, where the code is the last 3 digits of your roll number, for example `ali-007`.

```bash
git clone REPOSITORY-LINK
cd REPOSITORY-NAME
git switch -c firstname-code
mkdir -p members
code members/YOUR-ROLL-NUMBER.md
```

Write this in the file and save it (Ctrl/Cmd + S):

```markdown
# Your Full Name

- Roll Number: your full roll number
- GitHub: https://github.com/your-username
```

The repository is public, so do not add your phone number or email. Then run:

```bash
git add members
git commit -m "Add profile for YOUR-ROLL-NUMBER"
git push -u origin firstname-code
```

A sign-in window may open on your first push. Sign in with your own GitHub account.

Finally, on GitHub, open a **pull request** from your branch into `main` and merge it using **Create a merge commit**. Do **not** delete your branch.

## Done when

- [ ] The repository is public and correctly named.
- [ ] All members have accepted the invitation.
- [ ] The 02A form has been submitted.
- [ ] Every member has submitted the 02B screenshot.
- [ ] Every member has a branch, and a profile file in `members/` on `main`.
