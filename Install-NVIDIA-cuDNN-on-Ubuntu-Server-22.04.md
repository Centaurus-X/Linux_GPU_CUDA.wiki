# [Tutorial] Install NVIDIA cuDNN on Ubuntu Server 22.04


## Check System Requirements:

Ensure you are using Ubuntu 22.04 and have a compatible NVIDIA graphics card. CUDA should already be installed as cuDNN is a CUDA library.


## Install NVIDIA CUDA Toolkit:

If not already done, install the NVIDIA CUDA Toolkit. You can do this via the terminal with the following commands:


`sudo apt update`

`sudo apt install nvidia-cuda-toolkit`


## Download NVIDIA cuDNN:

Go to the NVIDIA cuDNN page (https://developer.nvidia.com/cudnn) and sign in or create an NVIDIA Developer account. Download the appropriate version of cuDNN for your CUDA Toolkit. Choose the Debian installation package for Ubuntu.


## Install cuDNN: 

Navigate to the download directory where the cuDNN Debian file is located in the terminal. Install cuDNN with:


`sudo dpkg -i <cudnn-debian-file-name>.deb`


#### Replace <cudnn-debian-file-name> with the name of the downloaded file.


## Configure Environment Variables: 

Add the cuDNN library paths to your environment variables by adding the following lines to your .bashrc or .zshrc file:


`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64`

`export CUDA_HOME=/usr/local/cuda`

Then, update your shell configuration with:


`source ~/.bashrc`

or for zsh:


`source ~/.zshrc`


## Test cuDNN:

To ensure cuDNN is properly installed, you can compile and run a simple CUDA program that uses cuDNN. Example programs can be found in the NVIDIA cuDNN documentation.


Please note that access to some NVIDIA download pages and resources may require a registered NVIDIA Developer account. Also, keep your system drivers up to date for the best performance and compatibility.





## [Network installation] Installer for Linux Ubuntu 22.04 x86_64:



### The base installer is available for download below.


[developer.nvidia.com](https://developer.nvidia.com/cudnn-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_network)



### Installation Instructions:



```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb

sudo dpkg -i cuda-keyring_1.1-1_all.deb

sudo apt-get update

sudo apt-get -y install cudnn
```



#### If CUDA is not yet installed

#### To install for CUDA 11, perform the above configuration but install the CUDA 11 specific package:



```
sudo apt-get -y install cudnn-cuda-11
```




#### To install for CUDA 12, perform the above configuration but install the CUDA 12 specific package:



```
sudo apt-get -y install cudnn-cuda-12
```






## If there occure a problem with the repository keys


```

wget -O ~/cuda-repo-key.gpg https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/3bf863cc.pub


sudo gpg --no-default-keyring --keyring /usr/share/keyrings/cuda-repo-keyring.gpg --import ~/cuda-repo-key.gpg

echo "deb [signed-by=/usr/share/keyrings/cuda-repo-keyring.gpg] http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/ /" | sudo tee /etc/apt/sources.list.d/cuda.list

sudo apt update

```
