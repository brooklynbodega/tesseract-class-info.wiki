**DO:**
- make small changes in PRs (100 lines of code max)
- your top priority is reviewing and merging code
- write meaningful commit messages
- handle merge conflicts with your teammates

```bash
# A group member creates a feature branch to start work on a small bit of the project
git checkout -b feature-branch-name-here

# Make code changes and commits
git add .
git commit -m "Introduce a new feature"

# Pull down commits to master that have been made while working on the feature
git checkout master
git pull origin master

# Merge these changes into the feature branch
git checkout feature-branch
git merge master

# Push the feature branch to Github
git push origin feature-branch
# Create a pull request in Github

# After the pull request has been merged, pull down the new commits in master
git checkout master
git pull origin master

# Delete the feature branch
git branch -d feature-branch
```