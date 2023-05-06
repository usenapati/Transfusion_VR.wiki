# GIT Process

This describes the process of cloning down the project, making a change, and pushing the change up for others to review, as well as how to merge that change into the development branch.

If you're unfamiliar with what GIT does and why it's important, I highly recommend watching [this video](https://www.youtube.com/watch?v=W7dbXl__Mmc). The basic summary is that git allows simultaneous development by keeping a remote and local copy of the code that can be branched off into separate environments where it's safe to experiment without tripping anyone else up.

We use a tool called `GitKraken` for this project. You can download the tool at this link: [https://www.gitkraken.com/](https://www.gitkraken.com/). If you would like to use Git Bash or any other git solution, that also works. However, we will only be providing instructions for using GitKraken.

This wiki is located within the github repo for the project. Access to this repo will be necessary for most steps below.

## Cloning the Repository
When you have GitKraken installed and opened (You might need to log into your github account first), you should be prompted with a window to clone a repository. 

Fill out the information for where you want your file to go, then you'll need a value for the repository link.
![image](https://user-images.githubusercontent.com/35875002/236646386-2595457f-84ba-4270-bf74-0f6623c8e3d3.png)

This information can be found on the Github repo in the highlighted location below.
![image](https://user-images.githubusercontent.com/35875002/236646239-63c5f072-b165-4b9d-90fd-67315c7708de.png)

Enter that value into GitKraken and it should clone the repository!

## Working off of the development branch

Now that you've got the repository cloned, here's the flow you would take to make a new feature and get it to the point that someone else can review it.

### 1. Check out the development branch

When you first clone the repo, you should have the `main` branch checked out. You can think of `main` as our current "Released" version of the game. A "Clean" copy. 

When we work on features, we want to start with the "dirty" counterpart to `main`, the `development` branch. This is a branch where, if an issue occurred, it wouldn't be the end of the world, because we have the "clean" copy on `main`.

In GitKraken we can find the `development` branch by looking under the section of the sidebar that says "Remote" and looking for where it says `development`. 

![image](https://user-images.githubusercontent.com/35875002/236646905-b2ff9b7b-9415-4c50-884f-ccea57a758e0.png)

To check out the `development` branch, you can either double click that option, or right click and select "Checkout origin/development" (The `origin/` prefix denotes that it is the "remote" copy of the branch - more on that later).

### 2. Create a feature branch off of development

If all of us worked on `development`, to be honest the chances are that we would be fine most of the time. However, if we all were working simultaneously, it would cause massive issues. This is where the idea of branching comes in - you create a branch off of development, where you can add new changes for whatever feature you're creating, and then it will be merged back in later. 

To create a new branch, you can click the "Branch" button (Ensure that you currently have the `development` branch checked out! When you hit this "Branch" button, it branches off of your currently checked out branch). 

![image](https://user-images.githubusercontent.com/35875002/236647110-4e5fc2d2-77e2-4d2e-b46c-dba7be473d6b.png)

Here you will be prompted to name your branch. The naming convention that we use is `\<YourName\>/\<description-of-feature\>`.

GitKraken should now show your new branch as being checked out

![image](https://user-images.githubusercontent.com/35875002/236647308-dead2112-33ce-4582-b15d-e93194a5dbe6.png)

### 3. Make changes and push them to remote

For this portion, it's important to understand the difference between a "Remote" and "Local" copy of a branch. With the way github works, there are two copies of each branch. There's a copy that's kept on your computer, that's called the "Local" branch. There is also a copy that is kept on Github's servers, that is the "Remote" branch. Other people on your team can only access the Remote copy of a branch, as the local copy is only kept on your computer.

When you first create your branch, there is only a local copy. To get your branch to the remote server, you'll have to go through a couple of things.*
* Staging - When you make changes, you can pick and choose which changes to stage for commit.
* Committing - Making a commit is like "confirming" a set of changes. It's you saying "yes, I'm sure, I want these changes to be made".
* Pushing - This is you taking any new commits and sending them to the remote copy of the branch (creating that remote copy if necessary) - allowing your teammates to access the changes.

\*Screenshots pending