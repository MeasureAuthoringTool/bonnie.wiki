# Contents
* [Committing code](#committing-code)
* [Creating a new branch](#creating-a-new-branch)
* [Updating your branch](#updating-your-branch)
* [Creating a pull request](#creating-a-pull-request)
* [Modifying commits](#modifying-commits)
* [Doing force pushes](#doing-force-pushes)
* [Doing major code refactors](#doing-major-code-refactors)
* [Pull requests policies](#pull-requests-policies)

# Committing code

1. Always check your diffs before committing.

    ```
    git diff
    ```

    You should be checking to make sure:

    1. You are committing what you expect
    1. All debugging statements are removed
    1. No junk is included (e.g. whitespace only changes)

1. Only commit remote code if it runs.

    You should never commit broken code. The only exception is if the commit is local and gets squashed/fixuped/etc. before pushing to the remote branch. All remote commits should run.

# Creating a new branch

To create a new branch, perform the following steps:

1. Update your local master branch to the most recent

    ```
    git checkout master
    git pull
    ```

    Note: we're doing a `git pull` here because there should be no local changes so nothing would be merged. If you want to keep things consistent so you're always doing the same thing, you can also do `git pull --rebase`.

2. Create a feature branch to contain your work

    ```
    git checkout -b <branch_name>
    ```

    Branch names should be lower case with underscores (e.g. `a_new_branch`).

3. Write some code

4. Check in your work (see [Committing Code](#committing-code))

    ```
    git diff
    git add <changed and new files>
    git status
    git commit -m <commit message>
    ```

5. Repeat steps 3 and 4 as needed.

# Updating your branch

Rebase against the remote branch when updating your local branch (don't just do a `git pull`).

```
git pull --rebase
```

This ensures that all of your changes are "played" on top of all of the remote changes, making your changes easier to track. Additionally, doing this avoids "merge" commits.

You can optionally configure your repo to automatically setup new branches to pull with rebase. Note that this wont configure your existing branches.

```
git config branch.autosetuprebase always
```

See the [Atlassian site on merging vs rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) for more details.

# Creating a pull request

To create a pull request from your local feature branch, do the following:

1. Get the latest code for `master` from the repository

    ```
    git fetch
    ```

2. Rebase your code onto `master`

    ```
    git rebase origin/master
    ```
    
    Consider squashing/fixuping some commits during the rebase to reduce noise. The commits should still tell the story of the development process. To do squashes/fixups, do:

    ```
    git rebase -i origin/master
    ```

3. Check to make sure only the changes you want are in your branch

    ```
    git diff origin/master
    ```

4. Run all tests locally

    ```
    bundle exec rake
    bundle exec rake jasmine:ci
    ```

5. Push branch to github

    ```
    git push --set-upstream origin <branch_name>
    ```

    If your branch has already been pushed to github, you may have to do a force push if there were any changes from the rebase. ONLY do this if all work on the branch has been complete and you are doing this with the full knowledge and agreement of everyone working on the branch.

    ```
    git push -f
    ```

6. Create pull request on github.

    If the repository you're working is a fork of some other repository, make sure the pull request is against master of the same fork, rather than the base project of the fork.

7. Ask someone to review your code and merge the request.

    Whoever is doing the eventual merge should make sure that branch is on top of the latest version of master when doing the merge. **All merges onto master should be fast forward requests.**

# Modifying commits

Do an interactive rebase with squashes and fixups to change commits. You might change a commit to reduce the number of commits (if you have a lot of very small commits that would make sense to put together), to re-order the commits (if the commits in a new order tell a better story), and to change the commit message (if the previous commit message didn't adequately reflect the content of the commit or if several commits got squashed or fixupped).

You should only do squashes and fixups if:

1. You are only changing local commits. The commits you are changing do not exist in the remote repository.
2. You are the only person using the remote branch. No one else has the remote branch checked out and is working on it.
3. You have complete agreement from all parties using the remote branch.
4. You are cleaning up a pull request.

# Doing force pushes

More-or-less, the same rules apply to force pushes as apply to changing commits:

1. You are the only person using the remote branch. No one else has the remote branch checked out and is working on it.
3. You have complete agreement from all parties using the remote branch.
4. You are cleaning up a pull request.

# Doing major code refactors

Major code refactors are dangerous and error-prone. Additionally, they can be confusing and disruptive if other people are working on the same code. However, they are also often necessary to maintain code clarity and correctness.

Major code refactors should only be done if:

1. You are refactoring your own code that is not being actively developed by others.
2. You have complete agreement from everyone using the code to do a code refactor.

If you think code someone has written needs to be refactored, tell that person or put the recommendation in a pull request comment so they can refactor it themselves (and learn!). This creates a conversation about the refactor - maybe a refactor isn't necessary or is a bad idea (maybe there's a good reason the code looks the way it does). These are important things to know before doing a refactor.

Major refactors should be contained within their own commits. Commits containing major refactors **should not** contain changes to functionality. This makes reviewing the code and checking the code for errors much easier.

# Pull requests policies
## Pull requests into master
* We require 2 reviewers to approve pull requests into master
* Send announcement email for each pull request
* A pull request should consist of:
  * a review of the code
  * running the code to test the functionality of the code.

## Pull requests into feature branches
* At least 1 reviewer required.
* For major feature branches, 2 reviewers should be required. Examples of major feature branches in Bonnie include measure_history, patient_dashboard, and cql.