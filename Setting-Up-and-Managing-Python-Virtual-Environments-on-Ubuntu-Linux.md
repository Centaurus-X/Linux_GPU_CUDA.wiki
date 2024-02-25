## Setting Up and Managing Python Virtual Environments on Ubuntu Linux


### Introduction

Python virtual environments are essential tools for Python developers. They allow you to manage separate environments for different projects, each with its own dependencies and libraries. This guide will walk you through setting up and managing Python virtual environments on Ubuntu Linux and provide a script for automating the process.

### Prerequisites

Ubuntu Linux (any recent version)

Python 3 installed (usually pre-installed on Ubuntu)

Basic knowledge of terminal commands


#### To make sure the software environment is reliable,


```
sudo apt install build-essential libssl-dev libffi-dev python3-dev
```


## Step 1: Installing virtualenv

First, you need to install the virtualenv package if it's not already installed. Open your terminal and run:


```
sudo apt-get update

sudo apt-get install python3-virtualenv
```


## Step 2: Creating a Virtual Environment

To create a new virtual environment, choose a directory where you want it to be located, then run:



```
python3 -m venv my_env
```

Replace myenv with your desired environment name.


## Step 3: Activating the Virtual Environment

Before using the virtual environment, you need to activate it. Navigate to your environment directory and run:


```
source my_env/bin/activate
```


Your prompt will change to indicate that you are now working inside the virtual environment.


## Step 4: Installing Packages

With the virtual environment activated, you can install Python packages using pip. For example:



##### You can work in your desire work directory in which your python files are located.


This will install the requests library in your virtual environment.


```
pip install requests
```






## Step 5: Deactivating the Virtual Environment


When you're done, you can deactivate the environment by running:


```
deactivate
```



## Step 6: Deleting a Virtual Environment


To delete a virtual environment, simply delete its directory:


```
rm -rf myenv
```



***


## Automation with a Bash Script


For convenience, you can automate the creation and activation of virtual environments using a Bash script. Here's a simple script example:



```
#!/bin/bash

# Function to create and activate a virtual environment
create_activate_env() {
    local env_name=$1
    virtualenv $env_name
    source $env_name/bin/activate
}

# Check if environment name is provided
if [ $# -eq 0 ]; then
    echo "Usage: $0 <env_name>"
    exit 1
fi

```



## Create and activate the environment



### create_activate_env $1

Save this script as create_env.sh, and make it executable:


```
chmod +x create_env.sh
```


To use the script, run:



```
./create_env.sh myenv
```

This will create and activate a virtual environment named myenv.



### Conclusion
Python virtual environments are a powerful tool for managing project-specific dependencies. With this guide, you can set up, manage, and automate virtual environments on Ubuntu Linux, enhancing your Python development workflow.