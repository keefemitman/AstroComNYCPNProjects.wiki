# Welcome to the PN Projects **Onboarding Tutorial**! 👩‍🏫 👩‍🏫 

In this tutorial we'll cover
* [creating and working with a GitHub account](#creating-and-working-with-a-GitHub-account) 🤖;
* [installing python](#installing-python) 🐍;
* [installing uv](#installing-uv) ⚡;
* [creating a project environment](#creating-a-project-environment) 🏗️;
* [writing and running code](#writing-and-running-code) 💻;
* [note taking](#note-taking) 📓!
* [Large-language models](#large-language-models) 🧠!

Once you're done here, maybe check out the [Gravitational Wave Resources](https://github.com/keefemitman/AstroComNYCPNProjects/wiki/Gravitational-Wave-Resources) page to learn about GWs! 🌊 

## Creating and working with a GitHub account 🤖 

GitHub is a cloud-based platform and hosting service where developers store, manage, and collaborate on code.
It functions like a massive digital filing cabinet powered by Git—a tracking tool that saves the history of code changes—allowing teams to work together seamlessly without accidentally overwriting each other's work.

Consequently, having a GitHub account is key for researchers to keep track of their work and share it with others!

### Creating a GitHub account

To create a GitHub account

1. Go to [https://github.com/](https://github.com/).
2. Click **Sign Up**.
3. Alternatively, click on **Continue with Google** to sign up using social login.
4. Follow the prompts to create your personal account.

Once you have an account, now you can make a **repository**! This is where your project/code will live.

### Creating a GitHub repository

To create a GitHub repository

1. In the upper-right corner of any page, select "+", then click **New repository**,
2. In the "Repository name" box, type whatever name you want your project to have, e.g., "PN trajectories" or "PN systems".
3. In the "Description" box, type a short description. For example, type "This repository is for my AstroComNYC 2026 project."
4. Select whether your repository will be Public or Private.
5. Select Add a README file.
6. Click Create repository.

### Installing Git

After all of this, your repository is live and tied to your account. But to work with it, you really want to link it to your local desktop.
To do this, you first need to install Git. To install Git, visit [this installation page](https://git-scm.com/install/windows) and follow the instructions associated with your local desktop's system. Once you can run ``git --version`` successfully in your terminal, we can now link your repository to your local desktop. To do this

### Cloning your repository

1. On your GitHub repository's page, click **<> Code**.
2. Copy the SSH link.
3. Open terminal, and type ``git clone <your copied SSH link> <path to where you want the directory/folder to be>``.

The last command will link your GitHub repository to a folder on your local desktop. In fact, if you run ``ls -a`` you can see files like ``.git`` and ``.github`` showing that your directory indeed links to a GitHub repository. Nice!

### Adding files to your repository

Inside your local clone of the repository, you can now create a file via, e.g., ``touch hello_world.py`` and "add it" to your repository via ``git add hello_world.py``. This tells Git that you want to keep track of this file. If you run ``git status`` Git will show you that it is now tracking this file. But your GitHub account doesn't know this yet! So you need to "push" it to GitHub. To do this, we first need to "commit" this change. To commit the work you've done, run ``git commit -m "<description>"`` where you should replace <description> with a short description of the changes you've made, e.g., "Add hello_world.py" file. Once you've committed your change, you can push it to the cloud by running ``git push``. And voila! You've successfully saved your code change and have created a log of the work that you've done.

But there's much much more to Git than what we've described here. After this tutorial, check out [Writing a good git commit](https://github.com/keefemitman/AstroComNYCPNProjects/wiki/Writing-a-good-git-commit) to learn how to write a useful Git commit and check out [the official GitHub page](https://docs.github.com/en/get-started/start-your-journey/hello-world) (as well as the linked pages) to learn more about how to use Git to the fullest. 

## Installing python 🐍

## Installing uv ⚡

## Creating a project environment 🏗️

## Writing and running code 💻

## Note taking 📓

## Large-language models 🧠