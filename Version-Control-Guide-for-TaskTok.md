Git / GitHub Workflow Guide for TaskTok Project.

# Clone the Repository
1. Copy the URL of Good-Enough-Incorporated/TaskTok Repo
2. In CMD or Terminal, navigate to where you want the repo.
3. Clone the repo
> git clone (URL of TaskTok from the Org Repo)

# Working with Git
1. Navigate into your cloned repo
2. Create a new branch:
> git branch 'branch-name'
3. Switch to your branch:
> git checkout 'branch-name'
4. Code some cool shit aka make changes.
5. Stage your changes
> git add . or git add 'file to add'
6. Commit your changes:
> git commit -m "your commit message"

# Pushing Changes to GitHub
1. Push your branch to Github:
> git push origin 'branch-name'
2. Check on GitHub to see your changes.

# Pull Requests and Merging
1. On GitHub, navigate to the TaskTok org Repo and click 'pull request'.
2. Select your branch and write a brief description of the changes you made for other people reviewing your code.
3. Click __Create Pull Request__.
4. Wait for approval from lead dev or other code reviewers.

# Keeping Local Dev Repo Updated
1. Switch to the main branch:
> git checkout main
2. Pull the latest changes:
> git pull origin main