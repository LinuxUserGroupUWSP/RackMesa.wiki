# What is Proxmox VE?
An excerpt from their website [here](https://www.proxmox.com/en/proxmox-ve):
>Proxmox VE is a complete open source server virtualization management software. It is based on KVM virtualization and container-based virtualization and manages KVM virtual machines, Linux containers (LXC), storage, virtualized networks, and HA clusters.

For a thorough list of features, check out their PDF Datasheet [here](https://www.proxmox.com/images/download/pve/docs/Proxmox-VE-Datasheet.pdf)

# Why do we care?
## Outline:
- Hypervisors
- KVM
- LXC and OpenVZ Containers
- Ceph storage cluster management integrated directly into UI (RBD usage for VMs)
- Gluster support
# How are we implementing it?
## Installation from ISO:
### Select installation method:
![Select installation method.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/1_SelectInstallProxmox.png)

### Accept license agreement:
![Accept license agreement.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/2_AcceptLicenseAgreement.png)

### Select storage:
![Select storage.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/3_SelectStorage.png)

There are some additional options when you click "options"...
![Additional storage options.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/4_AdditionalStorageOptions.png)

### Select country and time zone:
![Select country and time zone.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/5_SelectCountryAndTimezone.png)

### Set root password and email:
![Set root password and email.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/6_SetRootPassAndEmail.png)

### Set hostname and configure network interfaces:
![Set hostname and configure NIs](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/7_SetHostAndConfigureNIs.png)

### Wait...
![Wait for installation.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/8_WaitForInstall.png)

### Installation should be finished!
![Installation should finish.](https://github.com/LinuxUserGroupUWSP/RackMesa/blob/master/diagrams/proxmox/iso_installation/9_InstallationFinished.png)