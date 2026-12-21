# Windows 11 Virtual Machine Deployment Using Proxmox VE

## 1. Project Overview

This project documents the creation, installation and configuration of a Windows 11 virtual machine using Proxmox Virtual Environment (Proxmox VE).

The purpose was to gain practical experience with virtualisation, virtual hardware allocation, operating system deployment, network configuration and remote administration.

The project also involved testing Remote Desktop connectivity and investigating an operating system limitation encountered during implementation.

## 2. Technologies & Tools Used

- **Proxmox VE:** Virtualisation platform used to create and manage the VM.
- **Windows 11 Home:** Guest operating system installed on the VM.
- **Remote Desktop Connection (RDP):** Windows utility used to attempt remote access.
- **Command Prompt:** Used to inspect network configuration.
- **Networking:** IP addressing and virtual network connectivity.

## 3. Project Objectives

- Understand the fundamentals of virtualisation.
- Create and configure a virtual machine in Proxmox.
- Allocate virtual hardware resources (CPU, RAM and storage).
- Install and configure Windows 11.
- Identify the virtual machine's IP address.
- Understand how Remote Desktop works.
- Investigate connectivity issues and operating system limitations.
- Document the complete deployment process.

## 4. Video Demonstrations

The following videos document the practical implementation of the project.

### Video 1 – Virtual Machine Deployment

[Watch Video 01](https://youtu.be/0x2Cs_3bv2o)

### Video 2 – Virtual Machine Configuration

[Watch Video 02](https://youtu.be/wST1bidxLg4)

### Video 3 – Windows 11 Installation

[Watch Video 03](https://youtu.be/SLaiz0pnlS8)

### Video 4 – remote desktop setting

[Watch Video 04](https://youtu.be/fhdCyMsIBKw)

### Video 5 – windows VM Ip Address

[Watch Video 05](https://youtu.be/QJejsHBpTyI)

### Video 6 – Remote Desktop Testing and Troubleshooting

[Watch Video 06](https://youtu.be/M_cHhxdxFeg)

## 5. Implementation Process

### Phase 1: Virtual Machine Creation

- Accessed the Proxmox VE management interface.
- Created a new virtual machine.
- Configured the virtual machine's hardware resources.
- Prepared the VM for operating system installation.

### Phase 2: Operating System Installation

- Installed Windows 11 on the virtual machine.
- Completed the initial Windows setup.
- Configured the operating system for use.

### Phase 3: Network Configuration

- Inspected the virtual machine's network configuration.
- Used Windows networking tools to identify its IP address.
- Prepared the machine for remote connectivity testing.

### Phase 4: Remote Desktop Configuration

- Opened Windows Remote Desktop Connection using `mstsc`.
- Attempted to establish a connection to the virtual machine.
- Investigated the error indicating that remote access was not enabled.

## 6. Challenges Encountered

### Windows 11 Home Remote Desktop Limitation

The main challenge occurred during the Remote Desktop configuration stage.

The virtual machine was running Windows 11 Home, which does not support incoming connections through Microsoft's standard Remote Desktop host functionality.

Although the Remote Desktop Connection application was available on the host computer, the guest operating system could not accept the intended incoming RDP connection.

**Proposed solution:**

Use Windows 11 Pro instead, enable Remote Desktop in Windows Settings and verify that the network and firewall permit the connection.

### Troubleshooting and Problem Identification

Rather than assuming the issue was caused by incorrect IP addressing or network configuration, the Windows edition was investigated and identified as the underlying limitation.

This demonstrated the importance of checking software compatibility and operating system requirements when troubleshooting technical problems.

## 7. Limitations

- The project used Windows 11 Home instead of Windows 11 Pro.
- A successful incoming Remote Desktop connection was not achieved.
- Remote administration was therefore not fully demonstrated.
- The proposed Windows 11 Pro solution was documented but not implemented.

These limitations are acknowledged as part of the project rather than presented as completed functionality.

## 8. Lessons Learned

Through this project, I gained a better understanding of:

1. **Virtualisation:** How virtual machines operate independently using resources from a physical host.
2. **Hardware Allocation:** How CPU, memory and storage resources are assigned to virtual machines.
3. **Operating System Deployment:** How to install and configure Windows in a virtualised environment.
4. **Networking:** How to identify IP addresses and understand network connectivity between machines.
5. **Remote Administration:** How Remote Desktop can be used to manage computers remotely.
6. **Software Compatibility:** How different Windows editions offer different functionality.
7. **Troubleshooting:** How to investigate errors, identify underlying causes and determine appropriate solutions.
8. **Technical Documentation:** How to record implementation processes, challenges and proposed solutions.

## 9. Skills Demonstrated

- Proxmox VE administration
- Virtual machine creation and configuration
- Windows 11 installation
- Basic network configuration
- IP address identification
- Remote Desktop fundamentals
- Technical troubleshooting
- Problem identification and analysis
- Technical documentation

## 10. Project Status

**Status: Completed with limitations**

The Windows 11 virtual machine was successfully created and configured, and the operating system was installed.

Network configuration was investigated and Remote Desktop connectivity was attempted. However, the RDP connection was not successfully established because of the Windows 11 Home edition limitation.

The required solution was identified and documented.

## 11. Conclusion

This project provided practical exposure to virtualisation and Windows system administration using Proxmox VE.

Although the Remote Desktop implementation was not completed, identifying the Windows edition limitation provided an opportunity to develop troubleshooting and problem-solving skills.

The project established a foundation for further practical work involving virtualisation, networking and remote system administration.
