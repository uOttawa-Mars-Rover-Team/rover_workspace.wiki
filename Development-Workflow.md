GIT Workflow for Software Development:

Our workflow consists of three main types of branches: the master branch, the testing branch, and the features branches. The following diagram depicts how the different branches interact with one another.


![DevWorkflow](uploads/b251f1e6843c7b66307f5590840672fe/DevWorkflow.PNG)

**Master Branch:**

The master branch is contains all the code that will be used in _competition_. All the code in this branch must be working, tested, and be ready to be used on the rover. This branch is stable since it receives commits infrequently. It is also **protected**, meaning that developers cannot push a commit directly to it. Instead, a feature branch must first be merged into testing and then testing must be merged into master.

**Testing Branch:**

The testing