Pull Request Description

Thank you for contributing to Background Color Changer! Please complete the sections below so that maintainers can understand, review, and test your changes.

1. What Has Changed?

Describe the changes introduced in this Pull Request.

2. Why Was This Change Made?

Explain the purpose of the change. What issue does it address, or what improvement does it bring to the project?

Related issue: Closes #

Reason for this change:

3. Implementation Details

Briefly explain how you implemented the changes.

Files modified or added:

Key functionality or logic introduced:

Any dependencies added or removed:

4. How Was It Tested?

Describe the testing you performed. Include the test scenarios and their results.

Test scenario

Expected result

Actual result

Status

Example: Click the Change Background button

Background changes to a new colour

Pass / Fail

Example: Click the button multiple times

Background continues changing without errors

Pass / Fail

Example: Open the application in a supported browser

Application loads and functions correctly

Pass / Fail

Example: Check the application on a smaller screen

Content remains usable and properly aligned

Pass / Fail

Other (specify)

Pass / Fail

Additional testing notes:

Browser(s) used:

Any issues identified:

Screenshots or screen recordings (if applicable):

5. Security and Confidentiality Check

Important: Never include passwords, API keys, access tokens, private keys, credentials, confidential business information, or other sensitive data in your code, commits, screenshots, logs, or Pull Request description.

If you accidentally expose a secret, do not simply delete it from the latest commit. Revoke or rotate the exposed credential immediately and notify the repository maintainer.

6. Contributor Requirements

All contributors submitting changes to this project must adhere to the following requirements:

Coding Standards: Changes must follow the project's established coding conventions and standards.

Code Quality: Contributors must review their changes and ensure that unnecessary files, temporary files, and debugging code are not included in the submission.

Testing: Contributors must test their changes appropriately and document the testing performed in the Pull Request description.

Documentation: Relevant project documentation must be updated whenever a change affects existing functionality, processes, or usage instructions.

DCO Sign-off: Every commit submitted through a Pull Request must include the required Developer Certificate of Origin (DCO) sign-off using the Signed-off-by commit trailer.

7. Submission Guidelines – Push Access and Fork Workflow

A. Contributors with direct write access

Create a separate feature branch from main. Do not commit directly to main.

Make the required changes and test them locally.

Commit your changes with the required DCO sign-off.

Push your feature branch to the original repository.

Open a Pull Request with main as the base branch and your feature branch as the compare branch.

Review the Pull Request to ensure that it contains only the intended changes.

## Contributing Without Direct Repository Access

B. External contributors generally do not have direct write access to this repository. Please follow the fork-based contribution workflow.

### Step 1: Fork the Repository

1. Open the Background Color Changer repository.
2. Click the **Fork** button.
3. Create a fork under your GitHub account.

### Step 2: Clone Your Fork

Open your terminal and execute:

```bash
git clone https://github.com/<your-username>/background-color-changer.git
cd background-color-changer
```

### Step 3: Configure the Original Repository

Add the original repository as an upstream remote:

```bash
git remote add upstream https://github.com/<owner-username>/background-color-changer.git
```

### Step 4: Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### Step 5: Make and Commit Changes

Make your changes, test them and commit using a meaningful message with DCO sign-off:

```bash
git add .
git commit -s -m "feat: describe your changes"
```

### Step 6: Push to Your Fork

```bash
git push origin feature/your-feature-name
```

### Step 7: Create a Pull Request

1. Open your fork on GitHub.
2. Select **Contribute → Open pull request**, or use the Pull Requests tab.
3. Set the original repository as the base repository.
4. Select `main` as the base branch.
5. Select your feature branch as the compare branch.
6. Review the changes and create the Pull Request.

### Step 8: Keep Your Fork Updated

Before starting additional work, synchronise your local main branch with the original repository:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

Create a new feature branch from the updated main branch for subsequent contributions.

Thank you for contributing to the project!
