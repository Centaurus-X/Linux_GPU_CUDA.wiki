# Managing Multiple Python Versions on Ubuntu 22.04

This guide provides a comprehensive walkthrough for installing and managing multiple Python versions on Ubuntu 22.04. Specifically, it covers the installation of Python 10, Python 11, and Python 12, and how to switch between them using update-alternatives.


### Prerequisites

+ Ubuntu 22.04 server

+ Basic knowledge of the Linux command line

+ Sudo privileges



## Step 1: Installing Python


### Python 12 Installation


#### Install compiler tools


```
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev
```


#### Download Python 12:

Visit the Python Downloads Page and find the link for Python 12. Use wget to download it:


```
wget [Python-12-Download-Link]
```


#### Extract the Archive:


```
tar -xf Python-12.x.tar.xz

Configure and Install:
```


```
cd Python-12.x

./configure --enable-optimizations --prefix=/usr/local/python12

make -j $(nproc)

sudo make altinstall
```

Repeat for Python 11 and Python 10

#### Follow the same steps to download and install Python 11 and Python 10, adjusting the paths and version numbers accordingly.



## Step 2: Setting up update-alternatives


### Add Python Versions to update-alternatives:


```
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/python12/bin/python3.12 3
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/python11/bin/python3.11 2
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 1
Select Default Python Version:
Use update-alternatives to set the default Python version:
```


```
sudo update-alternatives --config python3
Select the desired version by typing the selection number.
```


## Step 3: Managing pip for Each Python Version

### Check pip Version:

#### Verify pip for each Python version:


```
/usr/local/python12/bin/python3.12 -m pip --version
/usr/local/python11/bin/python3.11 -m pip --version
/usr/bin/python3.10 -m pip --version
Upgrade pip:
Upgrade pip for each version:
```


```
/usr/local/python12/bin/python3.12 -m pip install --upgrade pip
/usr/local/python11/bin/python3.11 -m pip install --upgrade pip
/usr/bin/python3.10 -m pip install --upgrade pip
```


## Step 4: Configuring the PATH

Edit .bashrc or .bash_profile:

Open your .bashrc file:

```
nano ~/.bashrc
```

### Add Python Path:

Add the path to your preferred Python version at the top of the PATH variable:



```
echo "export PATH=\"/usr/local/bin/python3.12:\$PATH\"" >> ~/.bashrc
```


or


```
export PATH="/usr/local/python12/bin:$PATH"
Apply Changes:
Save the file and apply the changes:
```


```
source ~/.bashrc
```



## Conclusion


With these steps, you can manage multiple Python versions on your Ubuntu 22.04 system. This setup allows flexibility for different projects requiring specific Python versions.


