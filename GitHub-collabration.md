# ![GitHub Collaboration - Collaborator Method - Setup](./assets/hero.png)

**## Setup**

In this lecture, your instructor and a partner they've chosen will demo the GitHub collaboration workflow, and then you'll get the chance to do it all again yourself with a small team.

Before you begin collaborating, you will want to determine who will fill the following roles on your team:

- Programmer
- GitHub manager

Programmers will not manage the GitHub repo for the project but will contribute code to the repo.

GitHub managers will manage the project's GitHub repo while also contributing their own code to the repo.

For this activity, you should designate a single GitHub manager. This will help maintain a clear division of labor and avoid confusion about who is responsible for what task. Any other collaborators will fill the programmer role. In a larger project, you may designate multiple GitHub managers.

### Create a GitHub repository (***GitHub managers***)

> ⚠️ Only ***GitHub managers*** should complete this task.

Create a new ***public*** repository on [GitHub.com](https://github.com/) (i.e. the public GitHub, not this GitHub Enterprise version) named `github-collaboration`. ***Important***: as you create it, initialize the repository by adding a README file.

Do not clone this repository.

### Send the GitHub manager your GitHub username (***programmers***)

> ⚠️ Only ***programmers*** should complete this task.

Send your GitHub manager your GitHub username. They will need this information to complete a later step.

--------------------------------------------------------
# ![GitHub Collaboration - Collaborator Method - Add Collaborators](./assets/hero.png)

## About collaboration in a repository

You can collaborate with anyone on GitHub by adding them as a collaborator on a personal repository. Collaborators on a personal repository have read and write access to the code in the repository and the ability to take many other actions on the repository, as detailed [here](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-user-account-settings/permission-levels-for-a-personal-account-repository#collaborator-access-for-a-repository-owned-by-a-personal-account).

> 💡 Because of the extensive permissions they have, you should only add people you trust as collaborators on a personal repository.

You'll only need to do this setup once per repository.

## Inviting collaborators to a GitHub repo (***GitHub manager***)

> ⚠️ Only ***GitHub managers*** should complete this task.

Before you begin, you'll need the GitHub username of every programmer on your team - you should have received this information from them already.

On GitHub, navigate to the main page for the `github-collaboration` repo you created earlier.

Navigate to the repository **Settings** tab as outlined in red below. If you can't see the **Settings** tab, select the **...** dropdown menu, then select **Settings**.

![Screenshot of a GitHub repository page. The navigation bar at the top includes tabs - the 'Settings' tab is outlined in red.](./assets/repo-settings.png)

Once you're in the **Settings** tab, select **Collaborators** in the left nav as outlined in red below.

![Screenshot of the 'Settings' tab in a GitHub repository page. The sidebar on the left includes sections for 'General', 'Access', 'Code and automation', 'Security', and 'Integrations'. The 'Collaborators' link inside the 'Access' section is outlined in red.](./assets/repo-settings-collaborators.png)

As adding collaborators is a potentially dangerous action, you may be prompted to provide a password or authenticate with another method before you can add collaborators. If prompted, provide the necessary credentials to continue.

Once on the Collaborators page, you can add people as collaborators by selecting the **Add people** button outlined in red below.

![Screenshot of the 'Collaborators' section in the 'Settings' tab of a GitHub repository. The 'Manage access' section indicates no collaborators have been invited yet, and there is a green 'Add people' button outlined in red.](./assets/repo-collaborators.png)

A popup will appear. Type the username of the collaborator you wish to add in the search field, as shown outlined in red below.

![Screenshot of the 'Collaborators' section in the 'Settings' tab of a GitHub repository. The main content area shows a modal for adding a collaborator to the repository. The search field labeled 'Find people' is outlined in red.](./assets/repo-collaborators-search.png)

Select the username of the person you want to add as a collaborator from the list, as shown outlined in red below. The name of your collaborator will not match what is shown in the screenshot.

![Screenshot of the 'Collaborators' section in the 'Settings' tab of a GitHub repository. The main content area shows a modal for adding a collaborator to the repository. In the search field, 'ga-collaborator' is typed, and a result is highlighted and outlined in red.](./assets/repo-collaborators-search-results.png)

Finally select the **Add person to this repository** button outlined in red below (the name on the button will match the username of the person you want to add and will look different from the screenshot).

![Screenshot of the 'Collaborators' section in the 'Settings' tab of a GitHub repository. The main content area shows a modal for adding a collaborator to the repository. The 'ga-collaborator' username is selected, and below it is a green button labeled 'Add ga-collaborator to this repository' which is outlined in red.](./assets/repo-collaborators-search-add.png)

Inform the programmer you just added as a collaborator that you've added them. They'll follow the steps outlined below to join the repo as collaborators.

Repeat this process to add people as collaborators to this repo until everyone on your team with the programmer role has been added as a collaborator. Once you've completed this, skip to the **Clone the repo** step below.

## Accept the collaboration invitation (***programmer***)

> ⚠️ Only ***programmers*** should complete this task.

After your GitHub manager invites you as a collaborator on a repository, you will receive an email similar to the one shown below (check your spam/junk folder if you don't see it). Select the **View invitation** button outlined in red below.

![Email invitation from GitHub. The body of the email includes an invitation from @GA-Student to collaborate on the repository 'GA-Student/github-collaboration'. There is an option to accept or decline the invitation, with a link to view the invitation. The 'View invitation' button is outlined in red.](./assets/collaboration-invite-email.png)

> 🧠 No email? Not a problem. Navigate to the repository on GitHub (get the URL from your GitHub manager) and select the **View invitation** button as outlined in red below.
>
> ![Screenshot of a GitHub repository page. There is a callout at the top of the repo page, inviting you to collaborate on the repository.](./assets/repo-view-invite.png)

You'll be taken to a page prompting you to accept the invitation to collaborate. Accept it by selecting the **Accept invitation** button outlined in red in the screenshot below.

![GitHub collaboration invitation acceptance page. The page shows that GA-Student has invited the user to collaborate on the repository 'github-collaboration'. There are options to 'Accept invitation' or 'Decline'. The 'Accept invitation' button is outlined in red.](./assets/collaboration-invite-github.png)

You are now a collaborator on the GitHub manager's repository. Congrats! Continue to the **Clone the repo** section.

## Clone the repo (***GitHub managers and programmers***)

> ⚠️ Both ***GitHub managers*** and ***programmers*** should complete this task.

Open your Terminal application and navigate to your `~/` directory:

```bash
cd ~/
```

Clone the `github-collaboration` repo to your device.

> 🚨 As always, don't clone into a directory already initialized as a git repository as this will create a nested repo.

Enter the new `github-collaboration` directory, and open it in VS Code:

```bash
cd github-collaboration
code .
```
-------------------------------------------------------------------------------------------------
# ![GitHub Collaboration - Collaborator Method - Branching](./assets/hero.png)

**Learning objective:** By the end of this lesson, students will be able to create and work in branches.

## Branching

We've cloned the repository and are ready to start working on it. But how do we manage our changes and collaborate with others? This is where branching and working with branches come in.

You might already be familiar with the `main` branch of a repository. This is the default branch for a repo created on GitHub. It represents the main line of development on an application and is typically considered the most up-to-date source of truth for code in a repository. It has its own history, allowing you to view how it has changed over time.

Collaboration requires more complex branching than this though. If everyone worked on the `main` branch, it would be challenging to keep it up-to-date and ensure everyone collaborating on a project had a source of truth to reference. Therefore, when you collaborate, you'll work in a feature branch.

![Branches](./assets/branches-a.png)

Working in a branch allows you to create separate lines of development within a repository. This means you can work on different features, bug fixes, or experiments without affecting the code in the `main` branch. Each branch has its own history, allowing you to view how it has changed over time.

> 🧠 Branching is like creating a parallel universe where you can experiment with new features, fix bugs, or refactor code without affecting the main codebase. You can use branches even when you're working alone on a project - this is encouraged.

In the rest of this lesson, we'll use branching to collaborate with others on a shared codebase. Each developer will work on a separate branch, making changes and testing new features independently. Once the changes are complete, they can be merged into the main codebase through a pull request.

> 🧠 We will talk about merging and pull requests in later lessons.
![image](https://github.com/user-attachments/assets/c221d163-460a-47b0-bec2-47e2cffd9e32)


![Collaborating with branches](./assets/branches-b.png)

## Creating and naming a branch (***GitHub managers*** and ***programmers***)

> ⚠️ Both ***GitHub managers*** and ***programmers*** should complete this task.

Open the terminal in VS Code.

Let's start by viewing the list of branches that exist in this repo with the `git branch` command:

```bash
git branch
```

You should see a list of branches (the only branch currently is the `main` branch) with an asterisk (`*`) next to the branch you are currently on (`main`).

Hit the `q` key to exit this view.

Let's create a new branch on the repository we cloned in the previous lesson. Modify the below command and run it in your terminal:

```bash
git branch <identifier>/new-feature
```

> 🚨 Replace `<identifier>` (including the `<` and `>`) in the above command with an identifier that represents you - this could be your name, your GitHub username, a nickname, or something else of your choice, as long as it doesn't match the identifier someone else on your team has chosen.
>
> From now on, we'll refer to this branch as `<identifier>/new-feature` - remember that `<identifier>` will be different for you, and you should use the identifier you have chosen in place of `<identifier>`. When you use commands from this content you will need to adjust this name.
>
> When collaborating in a shared repository, it's important that branch names are unique. The above pattern helps ensure that the branches you create don't conflict with the branches others on your team create.

This command creates a new `<identifier>/new-feature` branch. Note that we separate words with the `-` character so that our branch names are kebab case.
![image](https://github.com/user-attachments/assets/2523febb-773f-4ded-a680-51dd53e8f32f)

![The main branch is used as the starting point for the identifier/feature branch.](./assets/collab-branching.png)

Because we were in the `main` branch when we created it, it will be created using the `main` branch as the starting point.

> 🚨 When collaborating, you will ***not*** write code in the `main` branch of a repository, ever. You will still interact with the `main` branch, but you will not write code there.

Let's view the list of branches to confirm that the new branch was created:

```bash
git branch
```

You should see a list of branches with an asterisk (`*`) next to the branch you are currently on (`main`).

Hit the `q` key to exit this view.

To switch to the new branch, use the below `checkout` command after modifying it:

```bash
git checkout <identifier>/new-feature
```

If you use the `git branch` command again, you should see the asterisk next to the new branch, indicating that you are now on the new `<identifier>/new-feature` branch.

Hit the `q` key to exit this view.

The prompt on your terminal should change as well. The screenshot below shows this flow.
![image](https://github.com/user-attachments/assets/eaecf644-1fe2-4756-a563-463b82072940)

![The branching flow we just completed, shown in the terminal](./assets/branching-terminal.png)

You've created a new branch and moved into it! 🎉

To review:

- `git branch` shows all the current branches - the branch you are currently in is indicated by an asterisk (`*`).
- `git branch feature-name` will create a branch named `feature-name`. Use your identifier here to help prevent duplicates.
- `git checkout feature-name` will change the current branch to the `feature-name` branch.

## Branches are parallel universes (***GitHub managers*** and ***programmers***)

> ⚠️ Both ***GitHub managers*** and ***programmers*** should complete this task.

Let's simulate what it will look like as you contribute code to a project.

When we used the `git branch <identifier>/new-feature` command, we created a new branch using the `main` branch as a starting point.

This means all the files and code in the `main` branch were duplicated into the `<identifier>/new-feature` branch. From now on, any code we write will ***only exist in this feature branch***. Let's demo this.

Create a new markdown file with a name of your choice. ***Important: ensure you don't use the same file name as any of your collaborators.*** Add a line of content to the file.

Stage and commit the changes:

```bash
git add -A
git commit -m "add parallel universe file"
```

Now checkout the `main` branch and look at the file again.

```bash
git checkout main
```

The file is gone! This is because the file was created on the `<identifier>/new-feature` branch. The `main` branch does not have the file because the changes were made on a separate branch. This is the power of branching. You can make changes to a branch without affecting the main codebase.

Check back out to the feature branch:

```bash
git checkout <identifier>/new-feature
```

Again, replace `<identifier>` (including the `<` and `>`) with the identifier you've chosen. Tab auto-completion can help you here!

The file is back! 🎉

> 🧠 You can switch between the branches as many times as you want. You'll need to commit any changes you wish to save on your current branch before switching to a new one. The changes you make in one branch will not affect the other branches.

## Remote vs. local branches (***GitHub managers*** and ***programmers***)

> ⚠️ Both ***GitHub managers*** and ***programmers*** should complete this task.

Currently, everything we have done is locally on our machine. On GitHub, we have a remote repository that we cloned. When we created the `<identifier>/new-feature` branch, we created a local branch. This means that the branch only exists on our machine.

We must push the branch to the remote repository to make it available on GitHub. Let's do that now. In your terminal, run the following command:

```bash
git push origin <identifier>/new-feature
```

Replace `<identifier>` (including the `<` and `>`) with the identifier you've chosen. Tab auto-completion can help you here!

The `git push` command takes two arguments:

- The remote repository (`origin`)
- The branch you want to push (`<identifier>/new-feature`)

> 💡 The `origin` is the default name for the remote repository. When you clone a repository, Git automatically creates a remote called `origin` that points to the original repository on GitHub.
![image](https://github.com/user-attachments/assets/eb0d02b6-e80f-4146-bae0-a44e675bde53)

![Pushing the 'identifier/new-feature' branch from our local repository to the 'identifier/new-feature' branch on the remote repository.](./assets/push-to-remote.png)

If you go to the repository on GitHub, you will see that there is now a `<identifier>/new-feature` branch. You may see multiple if many people on your team have all pushed!
![image](https://github.com/user-attachments/assets/fa73c0a7-5e07-4c0a-b0c8-ba913caaef7f)

![A repo on GitHub with multiple branches.](./assets/github-branches.png)
----------------------------------------------------------------------------
