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

1. Rebase against the remote branch when updating your local branch (don't just do a `git pull`).

    ```
git pull --rebase
    ```

    This ensure that all of your changes are "played" on top of all of the remote changes, making your changes easier to track. Additionally, doing this avoids "merge" commits.

    See the [Atlassian site on merging vs rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) for more details.

# Creating a pull request

To create a pull request from your local feature branch, do the following:


1. Get the latest code for `master` from the repository

    ```
