# General Workflow Guidelines

This section of the wiki deals with the general workflow guideline practices that should be followed while working on the Fortuna Project.

***Note: These are just guidelines, you can work however you like, but I felt some base instructions to fall back on is necessary.***

The section is divided into the following areas:
* Adding Features (i.e. Making stuff that wasn't there)
* Editing Features
* Bug Fixing

***
## Adding Features

**tl;dr Version: The general flow for this should be as follows:**

[[Create Or Assign An Issue To Yourself|General-Workflow-Guidelines#Create-Or-Assign-An-Issue-To-Yourself]] --> [[Create New Branch For That Issue|General-Workflow-Guidelines#Creating-A-Branch-For-Your-Issue]] --> Develop Your Stuffs --> Pull `master` Branch Into Working Branch --> Resolve Merge Conflicts (If Any) --> Create Pull Request --> Update Branch Based On Requested Changes (If Any) --> Merge Into Master Upon Approval

### Create Or Assign An Issue To Yourself

Issues should be created for any work to be done. They can be made in the **Issues** tab on the repository. If you need work to do, check the issues tab if there are any issues for features that are currently present. If you can do the work, select the issue and assign it to yourself.

You can also create an issue for yourself, but ***make sure there isn't an issue that covers what you're planning to work on already.***

When creating an issue, also include a label for the issue. The labels are already created for everyone's parts.

### Creating A Branch For Your Issue

Once you have an issue assigned for yourself, it's good practice to make a new branch for that specific issue from the master branch. Give an appropriate name for the branch so people can see what is happening in the branch. An example of a naming format would be ***"part of the project you're working on/what you're doing"***.

An example of the above formatting would be: If you're working an issue to add a API for retrieving marketplace sales, the naming would be like `api/creating-marketplace-sales-retrieval-api` (could be shorter, but nevermind that).