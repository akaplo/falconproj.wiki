**Welcome to the wiki!**

# **This page is for important git commands that everyone could use!**

## Branching
  *Creating Branches:
    - These steps will guide you through creating a branch and setting it up on Github correctly
      1. Create the branch locally:
         `git branch *branch_name*`
      2. Push the branch to the Github server and set your local branch to track it
         `git push --set-upstream origin *branch_name*`
     **DONE!**

  *Pulling Branches*
     - Want to pull a branch that you didn't create or maybe deleted from your computer accidentally? Look
       no further!
     - These steps will show you how to pull a branch you don't have:

      1. Assuming the branch exists on Github and not on your server:
          `git checkout -b *branch_name* origin/*branch_name`

          Correct response from terminal is:
                 *Branch **branch_name** set up to track remote branch **branch_name** from origin.
                 Switched to a new branch **branch_name***
     **DONE!**


  *Deleting Branches*
     - Use this to delete a branch from your local repo and the Github remote repo.
     - Contrary to what I said at our meeting, when a pull request is merged, the branch doesn't 
       disappear.  I think it should, but whatevs.  Follow these steps to kill your branch after it has
       been merged into Master.
            **Order is very important here**
      1. Delete it from your local repository first:
          `git branch -d *branch_name*`
              - Should this fail but you think it shouldn't've, retry the command with -D instead of -d,
                for "force delete"
      2. Delete it from the remote:
          `git push origin :*branch_name*
     **DONE!**


