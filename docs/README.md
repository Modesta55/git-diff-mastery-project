# Git Diff Mastery Project  
A Real-World DevOps Workflow Demonstration  
Day 10 — Cloud & DevOps Rebranding Journey

This project is a complete, hands-on demonstration of Git change-tracking skills using real DevOps files and a practical workflow inside **VS Code + WSL Ubuntu**.  
It simulates how DevOps engineers review, compare, validate, and track changes across configuration files, scripts, and infrastructure code.

The repository is intentionally structured like a real DevOps working environment.

---

# 📌 Project Goals

By completing this project, you demonstrate your ability to:

- Track changes in infrastructure and config files using Git  
- Compare versions and review code like a DevOps engineer  
- Use `git diff` commands effectively in daily workflows  
- Work with VS Code + WSL on Windows  
- Use Git to manage YAML, JSON, Bash scripts, and Terraform files  
- Produce documentation and screenshots suitable for a DevOps portfolio  

---

# 🏗️ Repository Structure

```bash
git-diff-mastery-project/
│
├── deploy_config.yml
├── app_config.json
├── scripts/
│   ├── deploy.sh
│   └── cleanup.sh
├── infrastructure/
│   ├── terraform.tfvars
│   └── main.tf
└── docs/
    └── README.md


🛠️ Tools Used

Windows 10/11

VS Code

WSL Ubuntu

Git

Terraform syntax

YAML / JSON

Linux Bash scripting



🚀 Step-by-Step Workflow (End-to-End)

This README includes all the steps required to reproduce the project exactly.

STEP 1 — Open the Project in WSL + VS Code

Open WSL terminal

Navigate to your DevOps folder:

cd ~/My-DevOps-Folder
mkdir git-diff-mastery-project
cd git-diff-mastery-project
code .


VS Code will open inside WSL (Linux environment).

STEP 2 — Create the Full Folder Structure

Inside the root folder, create:

scripts/
infrastructure/
docs/

STEP 3 — Create All the Files

Create these files manually in VS Code:

deploy_config.yml
app_config.json
scripts/deploy.sh
scripts/cleanup.sh
infrastructure/main.tf
infrastructure/terraform.tfvars
docs/README.md  ← this file you are currently reading


Paste the correct content from your project setup.

STEP 4 — Initialize Git

In the VS Code terminal (WSL):

git init
git add .
git commit -m "feat: initial project setup"


🎉 Your baseline version is created.

STEP 5 — Make Realistic Modifications

You will now make real-world DevOps-style changes to simulate a real workflow.

Modify deploy_config.yml

Change number of instances

Add timeout

Modify scripts/deploy.sh

Add a new validation echo

Modify infrastructure/terraform.tfvars

Change environment from staging to production

These changes will help you test every type of diff output.


STEP 6 — Practice All Git Diff Commands

Each section below tells you:

✔ What to run
✔ Why
✔ When to take the screenshot
✔ Title/caption for your LinkedIn documentation

✅ 1. Check Unstaged Changes

COMMAND:

git diff


WHEN: Immediately after modifying files
SCREENSHOT TITLE:
Unstaged Changes — Raw Differences Before Staging

✅ 2. Check Staged Changes

Stage only two files:

git add deploy_config.yml scripts/deploy.sh


Then run:

git diff --staged


WHEN: After staging selected files
SCREENSHOT TITLE:
Staged Changes — What Will Go Into the Commit

✅ 3. Ignore Whitespace Changes

Introduce extra spaces in main.tf.

Run:

git diff --w


SCREENSHOT TITLE:
Ignoring Whitespace Changes (git diff --w)

✅ 4. Compare Two Commits

Make a commit first:

git commit -m "feat: updated config and scripts"


Get commit hashes:

git log --oneline


Then compare:

git diff <hash1> <hash2>


SCREENSHOT TITLE:
Comparing Two Versions (git diff hash1 hash2)

✅ 5. Compare Unrelated Files
git diff --no-index deploy_config.yml app_config.json


SCREENSHOT TITLE:
Comparing Files Outside Git Index (git diff --no-index)

✅ 6. Word-Level Diff
git diff --word-diff deploy_config.yml


SCREENSHOT TITLE:
Word-Based Change Review (git diff --word-diff)

✅ 7. Summary of File Changes
git diff --stat


SCREENSHOT TITLE:
Summary of Changes (git diff --stat)

STEP 7 — Final Commit

Once all experiments are completed:

git add .
git commit -m "feat: completed git diff mastery project"

📸 Screenshot Checklist

You should have 7 screenshots:

Unstaged changes (git diff)

Staged changes (git diff --staged)

Whitespace ignored (git diff --w)

Commit-to-commit diff (git diff hash1 hash2)

File-to-file diff (git diff --no-index)

Word-level diff (git diff --word-diff)

Summary (git diff --stat)

These form the evidence of your mastery.

🧩 Real DevOps Use Cases Demonstrated

Reviewing IaC (Terraform) before deployment

Checking YAML/JSON changes in production configs

Validating script modifications during CI/CD

Ensuring deployments use correct environment variables

Avoiding whitespace errors that break YAML

Performing code reviews without an external tool

👩‍💻 Author

Nwachukwu Uchechi Modesta
Cloud Security & DevOps Engineer
