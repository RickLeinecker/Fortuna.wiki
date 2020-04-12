This section of the wiki deals with the general workflow guideline practices that should be followed while developing on the Fortuna Project.

***Note: These are just guidelines, you can work however you like, but I felt some base instructions to fall back on is necessary.***

The section is divided into the following areas:
* [[Adding Or Editing Features|General Development Guidelines#Adding Or Editing Features]] (i.e. Making stuff that wasn't there)
* [[Bug Fixing|General Development Guidelines#Bug Fixing]]

***
## Adding Or Editing Features

**tl;dr Version: The general flow for this should be as follows:**

[[Create Or Assign An Issue To Yourself|General Development Guidelines#Create Or Assign An Issue To Yourself]] --> [[Create New Branch For That Issue|General Development Guidelines#Creating A Branch For Your Issue]] --> [[Develop Your Stuffs|General Development Guidelines#Developing Your Solution]] --> [[Pull "master" Branch In|General Development Guidelines#Pull Master Branch Into Working Branch]] --> [[Resolve Merge Conflicts (If Any)|General Development Guidelines#Resolving Merge Conflicts]] --> [[Create Pull Request|General Development Guidelines#Make Your Pull Request]] --> [[Update Branch With Requested Changes (If Any)|General Development Guidelines#Update Branch With Requested Changes]] --> [[Merge Into Master Upon Approval|General Development Guidelines#Merge Into Master Upon Approval]] --> [[Delete Issue Branch|General Development Guidelines#Delete Issue Branch]]

### Create Or Assign An Issue To Yourself

Issues should be created for any work to be done. They can be made in the **Issues** tab on the repository. If you need work to do, check the issues tab if there are any issues for features that are currently present. If you can do the work, select the issue and assign it to yourself.

You can also create an issue for yourself, but ***make sure there isn't an issue that covers what you're planning to work on already.***

When creating an issue, also include a label for the issue. The labels are already created for everyone's parts. After that, include the issue in the Fortuna Development Project to link the issue into the board. Lastly, if you have defined milestones for your project, link it to whatever milestone this is a related to.

### Creating A Branch For Your Issue

Once you have an issue assigned for yourself, it's good practice to make a new branch for that specific issue from the master branch. Give an appropriate name for the branch so people can see what is happening in the branch. An example of a naming format would be ***"part of the project you're working on/what you're doing"***.

Examples of the above formatting would be as follows:

* **For API work:** `api/api-task-to-do`
* **For DB work:** `db/db-task-to-do`
* **For Casus work:** `casus/casus-work-to-do`
* **For Front-end work:** `front-end/front-end-work-to-do`

### Developing Your Solution

Do work. Your way. That's all.

**(Optional, but good to do):** Sometimes the `master` branch might be updated due to others' pull requests merging in while you're working on your issue. So to not be completely behind the progress of the `master` branch, pulling the updated `master` from GitHub into your branch regularly is often a good thing to do, so the files that don't have anything to do with your issue are up to date. Doing this may cause [[merge conflicts|General Development Guidelines#Resolving Merge Conflicts]] that you'll need to solve. Update your branch that is up in GitHub accordingly once everything is fine.

### Pull Master Branch Into Working Branch

Once you finish your implementation. It's good to pull the most updated version of the `master` branch into your working branch to make sure files that don't have anything to do with your issue are up to date. It also ensures you don't run into the following....

### Resolving Merge Conflicts

Ah, the dreaded merge conflict. The reasons these happen are too much to list. The typical reason for a merge conflict is that a file that you're currently editing has also been edited by someone else when you pulled a branch into yours (in this case, `master`). 

In the end, you'll have one of three choices:
* Use only the edits **in the file you're pulling in** (in our case, the `master` branch version)
* Use only the edits **from your file** (your file on your branch)
* Combine both edits from each, **if both are necessary**.

### Make Your Pull Request

Once you pulled the `master` branch in and fixed any merge conflicts, make sure your remote branch is updated with your local branch. After that, you can make your pull request to merge your branch into the `master` branch on GitHub. When you create a pull request, a generic template should load up for you with predefined fields for you to use.

There are a couple of things you should do when making your pull request:
* Make a link in the pull request to the issue you are working on.
  * You can do this by writing `Resolves #{Issue Number}`, where `{Issue Number}` is the number of the issue in the **Issues** tab. The `Resolves` keyword will link the pull request to the issue and automatically close the it when the pull request is merged.
* A brief description of the implementation. Short, but enough for us to understand.
* A description of a way to verify that the implementation is working as it should.

After all this is done, you can finalize your pull request by adding any requested reviewers and labels. After that, include the issue in the Fortuna Development Project to link the issue into the board. Then add it to the a related milestone you have defined, if possible. Then you can submit the pull request. Be sure to communicate out to anyone you want to specifically review the pull request.

### Update Branch With Requested Changes

After someone has reviewed your pull request, likely they'll have some suggested changes for you. So you can either update your local branch to adjust to those changes, or explain why you shouldn't implement the changes. After the discussions are finished and both sides are satisfied, the reviewer will approve your updates.

### Merge Into Master Upon Approval

Once your pull request is approved, you can merge the pull request to the `master` branch. Typically have the person who created the pull request merge the pull request, unless you're requested by the creator to merge it in their stead. Once the issue is merged, the issue on the GitHub Project board should move over to Done.

### Delete Issue Branch

Once your pull request is merged successfully, there is no need to keep the specific issue branch. Therefore, it should be safe to delete your issue branch from the list of active branches. If any further work needs to be done down the line on things related to your issue, a new branch should be made with its own issue at that time.

***
## Bug Fixing

Essentially the same steps as above, just with a couple of specific details:
* When creating an issue, there will be a specific option for reporting a bug. That option will open up a template that has some predefined fields for you to use related to reporting the bug. See [[Bug Reporting|Bug Reporting]] for more details.
* When naming a branch, typically use the format `bugfix/work-to-be-done`.