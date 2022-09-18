There are many excellent tutorials on Git and Gitlab available via Google. This page is mainly meant for those who have used Git before and only need a quick refresher or those who have used Github but not Gitlab. A cheat sheet of git commands is available at the end of the page.

# Creating a Branch

A branch can be created very easily with ```git checkout -b <branch-name>```, however, why not use Gitlab's built-in feature and link your branch to your issue? 

From the sidebar, select 'Issues' then navigate to the issue you wish to create a branch for. Select the down arrow beside the button that says 'Create Merge request'.

> ![image](uploads/09942048dec228bb291e58af0585b002/image.png)

From the dropdown select 'Create branch' instead of 'Create merge request and branch'.

> ![image](uploads/829474f23a35f1fca2ccf907c6515de4/image.png)

Make sure the source branch is testing. It should be this by default, but it doesn't hurt to double-check. The branch name will also be visible here. Using the automatic name will allow Gitlab to easily link the branch to the issue and us to quickly see what branch is for which feature. Click 'Create branch'. 

On your VM, open a terminal and navigate to your local copy of the repo by running ```cd ~/rover_workspace```. Run ```git fetch``` which will update the list of branches from our remote repository (what you see on Gitlab) without pulling. Make sure you have no uncommited changes on you current branch by running ```git status``` which shows the current status of your branch. If you have changes that you don't want to commit yet you might be interested in running ```git stash``` but I would recommend you read more about it [here](https://www.atlassian.com/git/tutorials/saving-changes/git-stash) first. It's a very useful command. Once you are ready to change to your new branch, run ```git checkout <branch-name>```.

Please see our page on our [Development Workflow](https://gitlab.com/uorover/rover_workspace/-/wikis/Coding-Practices/Development-Workflow) for why you should branch off testing.

# Creating a Pull Request

_**Before you do a pull request make sure your ROS package has the [standard README](https://gitlab.com/uorover/rover_workspace/-/wikis/Coding-Practices/ROS-Package-README-Standard) and that it is updated to reflect any changes you have made.**_ This is VERY IMPORTANT as it is the best way for us to document what all of our code does and help ensure our rover team can continue and grow on previous work each year. It's how we help our future teammates. 

There's multiple ways to do a pull request. One way is through the Merge Requests tab on the sidebar which has a similar set of steps. Personally, I like to select Repository from the sidebar, then Compare.

> ![image](uploads/c887d99f8a32c101dc56553cb30b7213/image.png)

Next select your branch as the source (here I've choosen GPS_Kalman_filter, it's an old unused branch) and 'testing' as the target (it should be that by default). Click 'Compare' and you should see the differences between you branch and testing. Give it a quick check over to make sure everything is as you expect it to be.

> ![image](uploads/bf3e5254e3b91760b866fdf034b30af9/image.png)

Next click 'Create merge request'. This will open a new page with lots of things we don't really care about for our purposes and you can leave as is, but feel free to check them out. The one thing you do need to do is to give a brief description of your changes so that the people who review your code know what you've done.

> ![image](uploads/64c542b33aa838e26168a4e505f646b8/image.png)

You can also review the changes that you will be merging into the main branch here too. When everything looks good and you're happy with it click the blue 'Create merge request' button. You should then see your merge request show up on the Merge requests page.

> ![image](uploads/ed81aae0cb67b611e6314f2c2c10aaba/image.png)

# Reviewing a Pull Request

As per our [Development Workflow](https://gitlab.com/uorover/rover_workspace/-/wikis/Coding-Practices/Development-Workflow) all pull requests need 2 approvals to be merged into testing. Anybody can review a pull request. 

To see all the current merge requests, click on 'Merge requests' on the sidebar. This will show a list of all current merge requests.

> ![image](uploads/a16ac1b578ce70549b4f53e3c10e5be7/image.png)

Select the merge request you want to review from the list. This will open the pull request page which shows lots of relevant info for the pull request including the description and all the current comments from other reviewers. Below the title there are four tabs: Overview, Commits, Pipelines and Changes. The most useful of these for a review will be Changes. The Changes tab allows you to easily see what has changed on this branch. (and what accepting and merging this branch in will change on the parent branch).

> ![image](uploads/878a6d570d182f105c32685cc999928a/image.png)

Please see the [Pull Requests & Code Reviews](https://gitlab.com/uorover/rover_workspace/-/wikis/Coding-Practices/Pull-Requests-&-Code-Reviews) for what is expected of code review comments. 

To create a new comment, hover over the line you want to leave the comment on and click the blue comment icon.

> ![image](uploads/43b6e1f82aa5b08360110a164892a28b/image.png)

Add you comment in the provided window. You can either add the comment directly with 'Add comment now' or start a code review with 'Start a review'. Doing a code review will allow you make multiple comments but not publish them until you're done the review. This means the nobody else will see them until you're done. Starting a code review will add this bar to the bottom of your screen.

> ![image](uploads/b1a4e29bc267e66cea70c7bfcb9bbb2c/image.png)

The bar allows you to quickly see all your pending comments or finish the review. After you're done looking at the code and making comments, click 'Finish review'. This will open a box for you to add a summary comment and chose whether you want to accept the pull request or not. Checking 'Approve pull request' will mark it as approved. Clicking 'Submit review' will publish all the comments and finish the review.

> ![image](uploads/6fd21ba0a6d9dac2459640837ec19291/image.png)

If you don't want to use Gitlab's code review feature but you do want to Approve a pull request, this can be done on the Overview tab by clicking the 'Approve' button under the description.

> ![image](uploads/ecaea0e5840869d047a01c1759e49e45/image.png)


# Git Cheat Sheet

**TODO**: add this

git status

git add

git commit

git pull

git push

git branch

git fetch

git stash

git stash save

git stash list

git stash pop

git stash apply
