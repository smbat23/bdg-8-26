# Python Data Analytics Course – GitHub Homework Submission Guide

Welcome to the Python Data Analytics course!

We will use **Git and GitHub** to distribute lecture materials, publish homework assignments, and submit your solutions.

You will need:
1. A GitHub account.
2. Git installed on your computer.
3. Basic knowledge of terminal commands (we will guide you through everything).

Follow the instructions below to set up your environment and submit your first homework.

---

# Part 1. Create a GitHub Account

If you already have a GitHub account, you can skip this section.

1. Open [https://github.com/](https://github.com/).
2. Click **Sign up**.
3. Enter your email address.
4. Create a password and choose a username.
5. Verify your email address.
6. Complete the registration process.

**Important:** Remember your GitHub username. You will need it when submitting homework.

# Part 2. Install Git on Your Computer

Git is a version control system that allows you to track changes in your code and collaborate with others.

1. Open [https://git-scm.com/downloads](https://git-scm.com/downloads).
2. Download Git for your operating system (Windows, macOS, or Linux).
3. Run the installer.
4. You can generally keep the default installation settings.
5. Complete the installation.

To verify that Git was installed successfully:

1. Open PowerShell, Command Prompt, or Terminal.
2. Execute:

```bash
git --version
```

You should see something similar to:

```text
git version 2.x.x
```

# Part 3. Configure Git

Before using Git, configure your identity.

Open your terminal and execute the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

Replace the values with your actual name and the email address associated with your GitHub account.

For example:

```bash
git config --global user.name "Armine Hakobyan"
git config --global user.email "armine@example.com"
```

Verify your configuration:

```bash
git config --global user.name
git config --global user.email
```

# Part 4. Find and Fork the Course Repository

A fork is your own copy of the original course repository. You will use it to submit your homework without needing write access to the teacher's repository.

1. Open the course repository:

   **https://github.com/smbat23/bdg-8-26**

2. Make sure you are logged in to your GitHub account.
3. Click the **Fork** button in the upper-right corner.
4. Keep the default repository name.
5. Click **Create fork**.

You now have your own copy of the course repository.

For example:

```text
Original repository (Teacher):
github.com/TEACHER_USERNAME/COURSE_REPOSITORY

Your fork (Student):
github.com/YOUR_USERNAME/COURSE_REPOSITORY
```

**Important:** Always work with your fork, not the teacher's original repository.

# Part 5. Clone Your Repository to Your Computer

Cloning means downloading your GitHub repository to your local computer.

1. Open your forked repository on GitHub.
2. Click the green **Code** button.
3. Select **HTTPS**.
4. Copy the repository URL.

Open your terminal and navigate to the directory where you want to store your course files.

For example:

```bash
cd Documents
```

Clone your repository:

```bash
git clone https://github.com/YOUR_USERNAME/COURSE_REPOSITORY.git
```

Navigate into the cloned folder:

```bash
cd COURSE_REPOSITORY
```

You now have a local copy of your repository.

**Note:** When you push your changes for the first time, Git Credential Manager may open a browser window asking you to authenticate with GitHub. Log in using your own GitHub account.

# Part 6. Create a Homework Branch

We will use a separate Git branch for each homework assignment.

For example, if your name is Armine and you are working on Homework 1, create a branch named:

```text
HW1_Armine
```

Execute:

```bash
git switch -c HW1_Armine
```

This command creates a new branch and switches to it.

You can verify your current branch:

```bash
git branch
```

The current branch will have an asterisk (*) next to its name.

**Important:** Follow the required branch naming convention for every homework assignment.

# Part 7. Write Your Homework Solution

Navigate to the appropriate homework folder.

For example:

```text
Homeworks/
    HW_1/
        README.md
        Solutions/
```

Create your Python solution inside the `Solutions` folder.

For example:

```text
Homeworks/
    HW_1/
        README.md
        Solutions/
            solution.py
```

You can use VS Code or any other code editor to write your solution.

**Important:** Do not modify the teacher's lecture notes or homework descriptions. Only add your solution files to the appropriate `Solutions` folder.

# Part 8. Commit and Push Your Solution

After completing your homework, open your terminal inside the repository folder.

First, check which files have been modified:

```bash
git status
```

Add your solution files:

```bash
git add .
```

Create a commit:

```bash
git commit -m "Submit HW1"
```

Push your homework branch to your GitHub fork:

```bash
git push -u origin HW1_Armine
```

Replace `HW1_Armine` with your actual branch name.

Your homework is now published on your GitHub account!

# Part 9. Create a Pull Request

This is the final step. A Pull Request (PR) allows the teacher to review your homework.

1. Open your forked repository on GitHub.
2. You should see a message suggesting that you compare your recently pushed branch.
3. Click **Compare & pull request**.
4. Check that the destination repositories and branches are correct.

They should look like this:

```text
Base repository: TEACHER_USERNAME/COURSE_REPOSITORY
Base branch: main

Head repository: YOUR_USERNAME/COURSE_REPOSITORY
Compare branch: HW1_Armine
```

5. Enter a title, for example:

```text
Homework 1 - Armine Hakobyan
```

6. Add a description if necessary.
7. Click **Create pull request**.

Congratulations! Your homework has been submitted.

The teacher can now review your Python code, add comments, and provide feedback.

---

# Part 10. Important Git Commands to Remember

| Command | Purpose |
|---|---|
| `git status` | Check the current status of your files |
| `git branch` | List local branches |
| `git switch -c NAME` | Create and switch to a new branch |
| `git switch NAME` | Switch to an existing branch |
| `git add .` | Stage your changes |
| `git commit -m "MESSAGE"` | Save changes locally |
| `git push -u origin NAME` | Publish your branch to GitHub |
| `git pull` | Download and integrate updates from the current remote branch |

# Homework Submission Checklist

Before submitting each homework, make sure:

- [ ] You are working in your own fork.
- [ ] You created a separate branch for the homework.
- [ ] Your solution is inside the correct `Solutions` folder.
- [ ] Your code is committed.
- [ ] Your branch is pushed to GitHub.
- [ ] You created a Pull Request targeting the teacher's original repository.

**Good luck, and happy coding!**