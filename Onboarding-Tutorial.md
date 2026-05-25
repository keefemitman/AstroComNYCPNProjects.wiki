# Welcome to the PN Projects **Onboarding Tutorial**! 👩‍🏫 👨‍🏫 

In this tutorial we'll cover
* [creating and working with a GitHub account](#creating-and-working-with-a-github-account-🤖) 🤖;
* [installing a file reader](#installing-a-file-reader) 👓;
* [installing Python](#installing-python) 🐍;
* [installing uv](#installing-uv) ⚡;
* [creating a project environment](#creating-a-project-environment) 🏗️;
* [creating a jupyter kernel and using notebooks](#creating-a-jupyter-kernel-and-using-notebooks) 🌽;
* [note taking](#note-taking) 📓;
* [large-language models](#large-language-models) 🧠!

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
2. In the "Repository name" box, type the name you want your project to have, e.g., "PN trajectories" or "PN systems".
3. In the "Description" box, type a short description. For example, "This repository is for my AstroComNYC 2026 project."
4. Select whether your repository will be Public or Private.
5. Select Add a README file.
6. Click Create repository.

### Installing Git

After all of this, your repository is live and tied to your account. But to work with it, you want to link it to your local desktop.
To do this, you first need to install Git. To install Git, visit [this installation page](https://git-scm.com/install/windows) and follow the instructions associated with your local desktop's system. Once you can run ``git --version`` successfully in your terminal, we can now link your repository to your local desktop. To do this

### Cloning your repository

1. On your GitHub repository's page, click **<> Code**.
2. Copy the HTTPS link.
3. Open terminal, and type 
```
git clone <copied HTTPS link> <path to where you want the repository>
```

The last command will link your GitHub repository to a folder on your local desktop. In fact, if you run ``ls -a`` you can see files like ``.git`` and ``.github`` showing that your directory indeed links to a GitHub repository. Nice!

### Adding files to your repository

Inside your local clone of the repository, you can now create a file via, e.g., ``touch hello_world.py`` and "add it" to your repository via ``git add hello_world.py``. This tells Git that you want to keep track of this file. If you run ``git status`` Git will show you that it is now tracking this file. But your GitHub account doesn't know this yet! So you need to "push" it to GitHub. 

To do this, we first need to "commit" this change. To commit the work you've done, run ``git commit -m "<description>"`` where you should replace <description> with a short description of the changes you've made, e.g., "Add hello_world.py file". Once you've committed your change, you can push it to the cloud by running ``git push``. 

And _voila_! You've successfully saved your code change and have created a log of the work that you've done.

But there's much much more to Git than what we've described here. After this tutorial, check out [Writing a Good Git Commit](https://github.com/keefemitman/AstroComNYCPNProjects/wiki/Writing-a-Good-Git-Commit) to learn how to write a useful Git commit and check out [the official GitHub page](https://docs.github.com/en/get-started/start-your-journey/hello-world) (as well as the linked pages) to learn more about how to use Git to the fullest. 

## Installing a file reader 👓

Whenever you write code, you need to write it to a file. Consequently, you need a way to open files!

While there's many options for doing this, one of the most user friendly options is VS Code. Check out VS Code's [webpage](https://code.visualstudio.com/) and install it if you want to be new school 👩‍🎤, or check out emacs' [webpage](https://www.gnu.org/software/emacs/) and install it if you want to be old school 👴.

## Installing Python 🐍

To install Python, the main language we'll be working with, visit [this installation page](https://www.python.org/downloads/) and follow the instructions for your local desktop's system. Once you can successfully run ``python --version``, congratulations! You can use Python!

To write some code and test it out, open up your ``hello_world.py`` file, type ``print("hello world!")`` and then run ``python hello_world.py``. Did it work?

## Installing uv ⚡

uv ([webpage](https://docs.astral.sh/uv/)) is a Python package and project manager, i.e., it keeps all of your various Python packages organized and specific to the project that you're working on so that you don't have to worry about running into conflicts when using the same environment for everything that you work on.

Other common tools for managing Python environments/packages include [virtual environments](https://docs.python.org/3/library/venv.html) and [conda](https://anaconda.org/channels/anaconda/packages/conda/overview), but we like uv!

To install uv, follow the instructions on [this installation page](https://docs.astral.sh/uv/getting-started/installation/).

## Creating a project environment 🏗️

Once you have uv installed, you can "initialize" a uv project by running ``uv init`` in your repository's directory. This will create a number of files like ``pyproject.toml`` and ``uv.lock`` which keep track of your Python packages. Try adding a Python package, like [numpy](https://numpy.org/), via ``uv add numpy``. Then, open ``pyproject.toml`` to see your project tracking numpy!

You can run python with your new uv environment by running, e.g., ``uv run python hello_world.py``.

To learn even more about how to use uv, check out the uv webpage [webpage](https://docs.astral.sh/uv/).

## Creating a jupyter kernel and using notebooks 🌽

While you can always just write and test code by working with typing in your python file and running it from your terminal,
another nice tool for writing and testing code during research is [Jupyter](https://jupyter.org/).

Jupyter, or more specifically Jupyter notebooks, allow you to write and run code in an interactive manner, i.e., in a jupyter notebook
you can execute one block of code at a time and the notebook will save the local variables so that you don't have to rerun the whole code
every time you make a subtle change. Furthermore, notebooks let you create plots and interactive tools with much more ease.

Before using a notebook though, you first need to create a "kernel" which is effectively just a python environment for your notebook.
From your uv environment, we first need to add ``ipykernel``, the package associated with jupyter notebooks, to our "development" environment by running
```
uv add --dev ipykernel
```
Then, we can create a kernel with
```
uv run ipython kernel install --user --env VIRTUAL_ENV $(pwd)/.venv --name=<name of your project>
```
Finally, launch your notebook with
```
uv run --with jupyter jupyter lab
```
and then select the kernel that you just created!

Jupyter notebooks are excellent for exploratory-stage research. But keep in mind that it's easy to introduce bugs into a notebook since you can run each block independently which means that the order you run your blocks in now matters. Whenever you're confident in a result, it's often best practice to port the code over to a standalone python script, rather than keeping it in a notebook.

## Note taking 📓

Note taking (in addition to code tracking!) is key for keeping track of your research progress. There are many ways to keep notes, so we'll let you decide how you want to document your work, but a few favorites are:

* [Obsidian](https://obsidian.md/),
* and [GitHub Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis).

Pick whichever you like and try to keep a log of the work that you do on a regular basis! (e.g., one log every 1 - 2 days)

## Large-language models 🧠

While we completely support the use of large language models, like ChatGPT, Claude, or Gemini, since the point of this project is to _learn_ the fundamentals of astrophysics research, we strongly encourage you to only use these models to ask questions, rather than do tasks for you. For example, asking ChatGPT "how can I integrate a 1D array in Python" and then reading through the response to understand how to do so is perfectly acceptable, but we'd like to avoid prompting ChatGPT with things like "write me a code to integrate a 1D array in Python" and then just copying the output and pasting it into a file in your repository. Your goal is to learn! Not to generate outputs. Use LLMs carefully!