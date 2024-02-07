# Proxmox_GPU_Passthrough
GPU Passthrough Guide for Proxmox


## Introduction

This guide provides step-by-step instructions on how to configure GPU passthrough for a virtual machine (VM) in Proxmox Virtual Environment (PVE). GPU passthrough allows a VM to use the host machine's GPU for improved performance, which is particularly beneficial for graphics-intensive applications.

### Prerequisites

Proxmox VE installed on a compatible host system
A GPU compatible with passthrough (check hardware compatibility)
Basic knowledge of Proxmox VE and VM management
Steps


## Step 1: Preparing the Host System

Update Proxmox VE: Ensure your Proxmox system is up to date.

`apt update && apt dist-upgrade`


### Modify the GRUB Configuration:

Edit /etc/default/grub to include the necessary kernel parameters.

`GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"`


Replace intel_iommu=on with amd_iommu=on if using an AMD CPU.

### Update GRUB and Reboot:

`update-grub && reboot`


## Step 2: Identifying the GPU


### List All IOMMU Groups:

Identify the IOMMU group of your GPU.

`find /sys/kernel/iommu_groups/ -type l`


## Step 3: Isolating the GPU

### Edit VFIO Modules Configuration: 

Add the GPU IDs to the VFIO module list.

`echo "options vfio-pci ids=xxxx:xxxx" > /etc/modprobe.d/vfio.conf`


#### Replace xxxx:xxxx with your GPU's IDs.


## Step 4: Configuring the VM

### Create a New VM: Set up a new VM in Proxmox using the usual methods.

### Modify VM Configuration: Add the following lines to the VM's configuration file (/etc/pve/qemu-server/<VMID>.conf):

`hostpci0: xxxx:xx:xx.x,pcie=1,x-vga=on`



## Step 5: Finalizing and Testing

Start the VM: Power on the VM and install necessary drivers for the GPU.

Test GPU Acceleration: Verify that the VM is utilizing the GPU correctly.


## Troubleshooting

Common Issues: Address common issues like black screen, driver errors, etc.
Community Support: Refer to the Proxmox forums for additional help.


## Conclusion

By following these steps, you can successfully set up GPU passthrough for a VM in Proxmox, allowing for enhanced graphics performance.



