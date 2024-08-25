Here I will describe how to set up a development environment using the devcontainer configuration with VSCode.

* [Install Dependencies](#install-dependencies)
* [Clone and Install the Plugins](#clone-and-install-the-plugins)
* [Open the Project](#open-the-project)
* [Configure Git](#configure-git)
* [SSH Agent Forwarding](#ssh-agent-forwarding)

## Install Dependencies

To set up your development environment, you will need three things:

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) for the devcontainer.
1. Install [Visual Studio Code](https://code.visualstudio.com/download) + [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
1. Install Python 3.12 to run the `scripts/install.py` script (cannot be run inside the devcontainer).

## Clone and Install the Plugins

Clone the project using the SSH URL (make sure your [SSH key is registered with GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)).

```
git clone git@github.com:zarillion/handynotes-plugins.git
```

Once cloned, you can install the plugins to your `AddOns/` directory using the `install.py` script. *You must run Windows Terminal as Administrator for the symlink creation to work!*

```
python .\scripts\install.py -c "C:\Program Files\World of Warcraft\_retail_\Interface\AddOns"
```

Change `_retail_` to `_beta_` or `_ptr_` to install the plugins for Beta/PTR servers.

## Open the Project

When you open the project in Visual Studio Code, it will automatically recognize that this project contains a dev-container configuration:

![image](https://github.com/user-attachments/assets/03bf923b-7b27-4095-9ecb-8c16596eda57)

Select "Reopen in Container" to build the development container and open the project inside of it. This container will include all of the dependencies needed to build the project, including Lua and Python.

## Configure Git

Before you can commit to the project, you will need to configure your username and email to match your GitHub account. Global git configuration settings will not be available within the container, so you'll need to set them locally. Run the following commands inside the container using the `TERMINAL` window in VSCode:

```
git config user.name "<username>"
git config user.email "<email>"
git config pull.rebase true
```

The last command (`pull.rebase true`) tells Git to not create a merge commit every time you run a `git pull`, and instead attempt to keep the history nice and linear with a rebase.

## SSH Agent Forwarding

The development container will automatically forward your SSH key from your agent into the container. However, on Windows this does not work without installing the latest available "ssh-agent" service. You can follow the instructions on [this wiki page](https://github.com/zarillion/handynotes-plugins/wiki/Install-OpenSSH-in-Windows) to get the latest agent.

You can run the following inside the container to check if your key has been forwarded:

```
# ssh-add -l
3072 SHA256:<hash> <comment>
```

If this command instead shows "The agent has no identities.", your key has *not* been forwarded into the container.