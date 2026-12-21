# Contributing to ORMIR-XCT

Thank you for your interest in contributing to ORMIR-XCT!

This guide explains how we collaborate, organize development work, and submit and review changes. 

> **Note:** ORMIR-XCT is currently being refactored towards version 2.0. During this period, all code changes should target the `refactor/v2` branch.
> **Please read the entire workflow below before getting started.**

---

## 1. How we organize our work on GitHub

We use GitHub to coordinate development and keep track of our progress.

Our work is tracked on the [**ORMIR-XCT Development project board**](https://github.com/orgs/ORMIR-XCT/projects/1). We use **issues** to describe tasks, improvements, bugs, and ideas, and **pull requests (PRs)** to propose and review the corresponding changes.

If you are **new to contributing on GitHub**, don't worry! The [ORMIR Guidelines on how to contribute to an ORMIR project](https://www.ormir.org/coding_guidelines/gh-contributing/) walk you through the basics, from forking and cloning a repository to creating a branch, committing changes, and opening your first pull request (PR).


### 1.1 Project board and iterations

On the [ORMIR-XCT Development project board](https://github.com/orgs/ORMIR-XCT/projects/1), we organize work into **iterations** of 5–6 weeks.
Each iteration starts with an ORMIR-XCT meeting, where we review what has been done and agree on priorities for the next iteration.

Each **row** of the board corresponds to a **unit of work**.
Each unit of work is described by an **issue**, which defines what needs to be done and why, and is associated with a corresponding **pull request (PR)**, which contains the implementation.



### 1.2 Issues and sub-issues

We use **issues** to describe **units of work**.

Here are some guidelines for creating issues:

- **Where, what and why.** Open an issue on the [ORMIR-XCT issue page](https://github.com/ORMIR-XCT/ORMIR-XCT/issues). Describe **what** you propose to contribute and **why** it is important.
- **Issues and sub-issues.** If an issue involves a substantial amount of work, create a **parent issue** to describe the **overall goal**, and split the work into sub-issues. Each **sub-issue** should represent a manageable piece of work that can be **addressed in *one* PR** and reviewed in a single sitting. In other words: **divide and conquer**! If you are unsure how to structure an issue or split a larger task into sub-issues, feel free to discuss it with the team.
    - Linking a sub-issue to its parent. On the sub-issue's page, go to the *Relationships* section in the right sidebar. Click the gear icon, select *Add parent*, and choose the relevant parent issue.
- **Labels.** During refactoring, add the label `refactor-v2` to all issues and sub-issues. Feel free to add other relevant labels as needed.
- **Adding issues to the project board.** In the issue's right sidebar, under *Projects*, add it to the ORMIR-XCT Development project and set the relevant iteration. Then check the issue on the [project board](https://github.com/orgs/ORMIR-XCT/projects/1) and complete its *Assignees* and *Status* fields.


### 1.3 Pull requests (PRs)

Once you have an issue to work on, you can start implementing the change **in your fork**. Use **one branch per PR** (see *1.5 Branches* below). When your **changes are ready**, open a **pull request (PR)**.

Here are some guidelines for opening PRs:

- **Open one PR per sub-issue.** We aim to keep PRs small and focused so that they are easier and faster to review.
- **Use separate commits for separate tasks.** This makes changes easier to review and allows reviewers to consider each part independently.
- **Use the PR template.** The template appears automatically in the PR description. It includes sections for the overview, motivation, changes, review instructions, and related issues. Please fill in all relevant sections.
- **Check CI results.** Automated checks (CI) run after you open a PR. Please make sure all checks pass before requesting a review.


### 1.4 PR review and merging

Review is an important part of our collaborative development process. It helps us maintain code quality and ensures that changes are understood by more than one person.

- **Update the issue status.** When your PR is ready for review, change the status of the corresponding issue on the [project board](https://github.com/orgs/ORMIR-XCT/projects/1) to *In review*.
- **Request a reviewer.** In the PR's right sidebar, under *Reviewers*, select one or more reviewers.
- **Get feedback and approval.** Every PR needs at least one approval before it can be merged. If you receive feedback on your PR, please address the comments or discuss them with the reviewer. Reviewing is a collaborative process, and questions or suggestions are welcome.
- **Merge strategy.** We use **Create a merge commit**, rather than squash merging. This preserves individual commits and keeps stacked branches in sync.
- **After merging.** **Close** the corresponding **issue** manually and update its status on the project board to *Done*.


### 1.5 Branches

During the refactoring, we use the following branches:

| Branch | Purpose |
|---|---|
| `main` | Contains the released 1.x code. During the refactoring, only documentation and repository settings can be changed on this branch. |
| `refactor/v2` | Branch for version 2.0. Changes are merged into this branch only through reviewed PRs. |
| Your fork | **Create one working branch per PR**, using a descriptive name such as `tb-thickness` or `folder-structure`. |

**Important:** All code contributions during the refactoring should be based on and **submitted against `refactor/v2`**, not `main`.

---

## 2. Questions and getting help

Contributing to a project can involve learning new tools, understanding existing code, or figuring out how the team works. You do not need to have everything figured out before getting started!

If you have questions or are unsure about any part of the process, you can:
- Ask for help at the next **ORMIR-XCT meeting**. You can find the calendar on [ormir.org](https://www.ormir.org/)
- Discuss your proposed changes with the **project coordinators** (find them on [ormir.org](https://www.ormir.org/groups.html))

We are happy to help you find your way around the project. Thank you for being part of ORMIR-XCT!
