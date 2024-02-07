# Documentation: Configuration and installation of NVIDIA drivers and CUDA on Ubuntu Server 22.04 LTS


This documentation covers the steps to install NVIDIA drivers and CUDA on Ubuntu 22.04, including disabling Secure Boot and using Python scripts to verify the installation.


Documentation: Configuration and installation of NVIDIA drivers and CUDA on Ubuntu 22.04
This documentation covers the steps to install NVIDIA drivers and CUDA on Ubuntu 22.04, including disabling Secure Boot and using Python scripts to verify the installation.


## Preparation: Disabling Secure Boot

Secure Boot may need to be disabled in the BIOS as it can cause issues with NVIDIA drivers. The process varies depending on the hardware, but generally you will need to go into the BIOS at system startup and turn off the Secure Boot option.

System update
Update your system to ensure that all packages are up to date:

`sudo apt update`

`sudo apt upgrade`


## Installing the NVIDIA drivers

Check the available drivers
Find out which drivers are recommended for your graphics card:

`ubuntu-drivers devices`


## Automatic installation

Install the recommended driver automatically:

`sudo ubuntu-drivers autoinstall`


## Manuelle Installation

Installieren Sie bei Bedarf einen spezifischen Treiber manuell:

`sudo apt install nvidia-driver-xxx`


## Neustart

Starten Sie das System neu, um die Treiberinstallation abzuschließen:

`sudo reboot`


## Verification

After restarting, you can check the installation with the following command:

`nvidia-smi`



## Blacklisting of Nouveau & AMD drivers

### Create a blacklist file

Create a blacklist file for Nouveau and AMD drivers:


### sudo nano /etc/modprobe.d/blacklist-nouveau.conf


Add the following lines:


`blacklist radeon`

`blacklist nouveau`

`options nouveau modeset=0`




### Updating initramfs

Update initramfs to apply the changes:

`sudo update-initramfs -u`


Restart
Restart the system.

`sudo reboot`



## Installing CUDA


### Prerequisites

Remove previous CUDA versions, if available:

`sudo apt-get --purge remove cuda`


### Add CUDA repository

Add the CUDA repository and update:


`sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/3bf863cc.pub`


`sudo add-apt-repository "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/ /"`


`sudo apt-get update`



## CUDA installieren

Installieren Sie CUDA:

`sudo apt-get install -y cuda`


Configure environment variables
Add CUDA to your PATH and configure the library paths:


`echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc`
`echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc`
`source ~/.bashrc`


Checking the CUDA installation
Check the installation of CUDA:

`nvcc --version`



## Testing the GPU & CUDA with Python

TensorFlow test script
Install TensorFlow and execute the following script:


```code
[python]

import tensorflow as tf

print("Is Built With CUDA: ", tf.test.is_built_with_cuda())
print("Available GPUs: ", tf.config.list_physical_devices('GPU'))

with tf.device('/device:GPU:0'):
    a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
    b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
    c = tf.matmul(a, b)

print("Matrix Multiplication Result:\n", c)


```


## PyTorch test script

Install PyTorch and execute the following script:



```code
[python]

import torch

print("Is CUDA available: ", torch.cuda.is_available())
print("CUDA Version: ", torch.version.cuda)

a = torch.tensor([1., 2.], device=torch.device('cuda:0'))
b = torch.tensor([3., 4.], device=torch.device('cuda:0'))
c = a + b

print("Addition Result: ", c)

```


## Summary

This documentation provides a comprehensive guide to installing and configuring NVIDIA drivers and CUDA on Ubuntu 22.04, including testing the installation with Python. Note that this guide covers general steps and specific system configurations may vary.





















































































