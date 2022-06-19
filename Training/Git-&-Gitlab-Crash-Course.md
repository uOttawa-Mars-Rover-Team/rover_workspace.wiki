There are many excellent tutorials on Git and Gitlab available via Google. This page is mainly meant for those you have used Git before and only need a quick refresher or those who have used Github but not Gitlab.

# Creating a Branch

A branch can be created very easily with ```git checkout -b <branch-name>```, however, why not use Gitlab's built-in feature and link your branch to your issue? 

From the sidebar, select 'Issues' then navigate to the issue you wish to create a branch for. Select the down arrow beside the button that says 'Create Merge request'.

![image](uploads/09942048dec228bb291e58af0585b002/image.png)

From the dropdown select 'Create branch' instead of 'Create merge request and branch'.

![image](uploads/829474f23a35f1fca2ccf907c6515de4/image.png)

Make sure the source branch is testing. It should be this by default, but it doesn't hurt to double-check. The branch name will also be visible here. Using the automatic name will allow Gitlab to easily link the branch to the issue and us to quickly see what branch is for which feature. Click 'Create branch'. 

On your VM, open a terminal and navigate to your local copy of the repo by running ```cd ~/rover_workspace```. Run ```git fetch``` which will update the list of branches from our remote repository (what you see on Gitlab) without pulling. Make sure you have no uncommited changes on you current branch by running ```git status``` which shows the current status of your branch. If you have changes that you don't want to commit yet you might be interested in running ```git stash``` but I would recommend you read more about it [here](https://www.atlassian.com/git/tutorials/saving-changes/git-stash) first. It's a very useful command. Once you are ready to change to your new branch, run ```git checkout <branch-name>```.

# Creating a Pull Request

# Reviewing a Pull Request