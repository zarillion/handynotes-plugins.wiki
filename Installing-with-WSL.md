Here I will describe how to install Python and Lua + dependencies inside WSL and have VSCode utilize them.

# Enable and Install Ubuntu (latest)

Follow the [instructions here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to enable WSL 2 on your machine and start a Linux subsystem. When you reach the point where it asks you to choose a flavor of Linux from the Microsoft Store, install [Ubuntu 20 LTS](https://www.microsoft.com/en-us/p/ubuntu-2004-lts/9n6svws3rx71?activetab=pivot:overviewtab). Create a username and password for your WSL linux account when you start it for the first time.

> ⚠️ If your subsystem fails with `The virtual machine could not be started because a required feature is not installed`, google the error code (i.e. `0x80370102`) to find solutions. In my case, I had to enable CPU virtualization in my BIOS settings to resolve the error.

We also recommend you install [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/get-started), which offers a terminal experience closer to [iTerm](https://iterm2.com/) on OSX.

# Install Dependencies

Next we'll install our language dependencies, Lua and Python.

```
sudo apt-get update
sudo apt-get install python-is-python3
sudo apt-get install lua5.3 liblua5.3-dev luarocks
sudo luarocks install luacheck
```

Running the following commands will confirm the versions of each language:

```
$ python --version
Python 3.8.2
$ lua -v
Lua 5.3.3  Copyright (C) 1994-2016 Lua.org, PUC-Rio
```

# Configure Git

Next you will want to configure Git with your username and email to match your GitHub account.

```
git config --global user.name "Zarillion"
git config --global user.email "zarillion@zarillion.com"
git config --global pull.rebase true
```

The last command (`pull.rebase true`) tells Git to not create a merge commit every time you run a `git pull`, and instead attempt to keep the history nice and linear with a rebase.