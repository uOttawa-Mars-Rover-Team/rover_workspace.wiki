# GIT Workflow for Software Development:

Our workflow consists of three main types of branches: the master branch, the testing branch, and the features branches. The following diagram depicts how the different branches interact with one another.


![DevWorkflow](uploads/b251f1e6843c7b66307f5590840672fe/DevWorkflow.PNG)

**Master Branch:**

The master branch is contains all the code that will be used in _competition_. All the code in this branch must be working, tested, and be ready to be used on the rover. This branch is stable since it receives commits infrequently. It is also **protected**, meaning that developers cannot push a commit directly to it. Instead, a feature branch must first be merged into testing and then testing must be merged into master.

**Testing Branch:**

The testing branch is the main branch used during development. All feature branches will be created using it. Similar to the master branch, all code contained in the testing should be working and be well tested. Since all feature branches will be merged into testing though, it is possible for breaking changes to  happen. The testing branch is also **protected**, so developers can only merge features branches into it.

**Feature Branch**

Feature branches are used to develop pieces of code that will contribute functionality to our larger software project. Generally a feature branch should reflect a task described in an open Gitlab issue. When the issue is create, a feature branch will be created by branching off of the testing branch. Then, the code for the feature is developed and tested. When the code is ready to be merged back into the testing branch, a merge request must be created. At this point, other developers will have the chance to review code in the feature branch before it can be approved for merger. Once approved, the feature branch will be merged into testing. Usually when this is done, the feature branch is deleted so that GIT stays clean. When a new feature is merged with testing, developers should pull the latest changes from testing into their respective features branches so that they remain up to date.

# Merge Requests