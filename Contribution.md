Here's a beginner-friendly, step-by-step guide for forking a repo, making changes in a branch, and creating a pull request against the original repo on GitHub using Visual Studio Code (VSCode).

# Install Git:
a. Go to `https://git-scm.com/downloads` and download the Git installer for your operating system.
b. Install Git with the default settings.


# Fork the repository:
a. Go to the original repository on GitHub.
b. Click on the "Fork" button at the top right corner of the page. This will create a copy of the repository under your GitHub account.


# Install Visual Studio Code (VSCode):
a. If you haven't already installed VSCode, download it from https://code.visualstudio.com/download and install it for your operating system.

# Open VSCode and clone the forked repository:
a. Open VSCode.
b. Click "File" -> "Clone Repository."
c. In the search bar, type the name of the forked repository and select it from the list.
d. Choose a folder on your computer where you want to clone the repo, and click "Select Repository Location."
e. Click "Open" when the cloning is finished.

# Configure Git in VSCode:
a. Open the terminal in VSCode by clicking "Terminal" -> "New Terminal."
b. Configure your Git name and email by running these commands:

```shell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```
***Replace "Your Name" and "[your.email@example.com](mailto:your.email@example.com)" with your own information.***

# Add the original repository as a remote:
a. Go to the original repository on GitHub and click the "Code" button to copy the URL.
b. In VSCode's terminal, run:

```shell
git remote add upstream <original_repository_URL>
```
**Replace <original_repository_URL> with the copied URL.**

# Create a new branch for your changes:
## a. Update your local repository with the latest changes from the original repository by running these commands in the terminal:

```shell
git fetch upstream
git checkout main
git merge upstream/main
```

## b. Create and switch to a new branch by running:

```shell
git checkout -b <new_branch_name>
```
**Replace <new_branch_name> with a descriptive name for your branch (e.g., "bugfix", "feature", etc.).**

# Make your changes:
a. Edit the necessary files in VSCode.
b. Save your changes by clicking "File" -> "Save All."

# Commit your changes:
a. In the "Source Control" panel on the left sidebar, click the "+" icon next to the files you want to commit.
b. Enter a commit message in the text box at the top.
c. Click the checkmark icon to commit your changes.

# Push your changes to your forked repository on GitHub:
a. In the terminal, run:

```perl
git push origin <new_branch_name>
```
**Replace <new_branch_name> with the name of your branch.**

# Create a pull request (PR) against the original repo:
a. Go to your forked repository on GitHub.
b. Click "Pull Requests" -> "New Pull Request."
c. Click "compare across forks" and select the original repository as the "base repository" and your fork as the "head repository."
d. Make sure the branches are selected correctly (your branch should be on the right side).
e. Add a title and description for your pull request, explaining the changes you've made.
f. Click "Create Pull Request" to submit your changes for review.

# Wait for feedback or approval:
a. The maintainers of the original repository will review your changes. They may request changes, ask for clarification, or approve your pull request.
b. If changes are requested, you can make additional commits to your branch and push them to your fork. These updates will automatically be added to the pull request.

# Merge and clean up (if your PR gets approved):
a. Once your pull request is approved, the maintainers of the original repository may merge your changes into their project.
b. If you want to delete your branch after the merge, click the "Delete branch" button that appears after the merge is completed on the pull request page.

That's it! You've successfully forked a repo, made changes in a branch, and created a pull request against the original repo on GitHub using Visual Studio Code.