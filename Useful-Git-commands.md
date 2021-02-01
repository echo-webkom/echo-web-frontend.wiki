# ALWAYS REMEMBER TO PULL BEFORE YOU DO ANYTHING

Pulling the newest changes prevents you from working on old versions of the repository.

`git pull`

You should also clean up your dependencies if you have pulled in any new updates.

`rm -rf node_modules`

`yarn cache clean`

`yarn`

# Creating and checking out a new branch

When creating a new branch its important to use the correct 'tag', and to name the branch appropriately.
- When developing a new feature, use `feature/name-of-branch`
- When quickly fixing a bug in develop, use `hotfix/name-of-branch`

First you create and checkout the branch.

`git checkout -b tag-name/name-of-branch`

When you want to push this new branch to 'upstream' (in our case to the repository you see on Github), you need to make a branch on the upstream version of the repository.

`git push --set-upstream origin tag-name/name-of-branch`

If the branch already exists upstream, you would only need to type `git push`.

# Checking out an existing branch

First you checkout the desired branch.

`git checkout tag-name/name-of-branch`

When checking out an existing branch, you should always clean up your dependencies.
This prevents weird runtime or build errors.

`rm -rf node_modules`

`yarn cache clean`

`yarn`

# Checking the latest commits and commit messages

`git log`

# Listing all your local branches

`git branch`