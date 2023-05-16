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

# Create a New Weapon Blueprint

## Part 1 - The Blueprint Class

### Create a new Blueprint Class

Through your preferred method, create a new blueprint class. I would prefer that this blueprint live in the folder `Content>Transfusion>Blueprints>PlayerInteractibles>Weapons`.

When creating the blueprint, choose the Weapon class as its parent.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/b6529162-96a6-48de-bd78-d06697d96e38)

When it's created, you should see a number of inherited components related to sword logic.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/7af29816-d7c1-4659-aa7a-707313daf813)

At this point, the new weapon will actually work. You can put it into a scene, pick it up, slice enemies with it, etc. There's just no power-up on it.

### Overriding parent functions

When working with this new blueprint class there'll be a lot of places that you can plug in to execute logic. 

In the blueprint, find the "Override" button in the menu near the functions, and it'll open up a window with functions in parent classes that can be overridden.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/303854fa-4db7-4469-868f-acde7bf4eceb)

### Create New Powerup Logic

There's not a lot of tutorializing I can do here, each powerup is going to be specific to the weapon. I can at least provide relevant functions to override.
* `UseMagic` - Activates when the powerup button is pressed while the player is holding a weapon
* `ToggleMagicActive` - Happens when the weapon's magic toggles between active/inactive (ready to use/not ready to use)
    * This function would best be used to trigger specific effects per weapon when the magic is ready

You'll also probably want to create a new function to be used when whatever powerup you create runs out, then that function can be called on a timer.

## Step 2 - The Model

### Create and Import the model

Use all the standard settings, bring in the static mesh like you would any other. Preferably this should live in its own folder under `Content>Transfusion>Models`.

### Set up collision

The default simple collision will likely not be good enough for the weapons, in previous cases it has made using the swords feel really clunky, with them colliding with things when they're not really touching them.

To see this, in the mesh editor, check "Simple" under Collision

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/dcc0fcd0-1f26-4770-affb-07565a19e6ea)

For other static meshes, you could just set it to use the complex collision and it would be dandy (it not a little less efficient...). However, for a physics object, we can't use complex collision. So we need to set up a new simple collision.

To do this, select the simple collision volume by clicking the wireframe created by viewing it earlier, and then hit delete.

Now to get the new collision, click Collision in the top bar this time (different button than before) and select "Auto Convex Collision".

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/cd946f86-ef9d-457f-a9be-48ccac3dcabb)

This opens a small box with settings and an "Apply" button. I find the default settings to work fine. Click "Apply" and it should add a more accurate collision boundary around the mesh.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/7d3e1fa1-7cdf-46de-8f4f-c50b4556e4b4)

### Add Sockets

There are four necessary sockets used in the blueprints. 
* GrabHandle - Socket in the location and rotation that the player will grab the handle of the weapon
* GrabHandleLeft - Similar to the previous, but flipped so that the hand model will have the rotation of the left hand
* CollisionStart - Socket at the very tip of a sword - used for detecting swing width
* CollisionEnd - Socket at the hilt of a sword - partner to the previous

Honestly, getting the positions and rotations right on these is a bit of a task. I would recommend copying over the positions from the main sword model, and adjusting from there.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/a63f8519-1467-47c1-9545-d3427b721bd4)

### Changing the model in the Blueprint

In the blueprint made in Part 1, there are now some adjustments to make now that the model is ready. First, the mesh itself needs to change. On the top level component, change out the mesh.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/a76169f9-c758-4a90-8e82-fde36f4ebff2)

You'll also need to adjust the transforms of the slice plane and stab plane components. These are used for hit detection.

![image](https://github.com/usenapati/Transfusion_VR/assets/35875002/d546ffdc-d7ed-4460-8c55-68be8effd1c4)

After all these steps are taken, the new weapon is ready to test, adjust, and get feeling good. Good luck!