# Building and Hardening a Virtual Homelab from Scratch

This project demonstates the practical understanding of CompTIA A+

## OS Installation using a virtual machine: 

### **-Windows:**

For this case you would have to download the windows 10 iso image directly form the microsoft website and have it on your device. When you open your virtual machine, you set out the name for the VM you wish to create, designate the folder in which you want to place the VM in and choose the iso file from your device. As shown here:
<img width="990" height="690" alt="Windows 1" src="https://github.com/user-attachments/assets/60404f4b-3b41-43ee-9228-41f95fd13f96" />

Next would be for you to set up your user name and password and for you to provide a host name and product key if available. As shown:
<img width="992" height="687" alt="WIndows 2" src="https://github.com/user-attachments/assets/4939fcb8-5a80-45a6-9312-4c47c94b0f92" />

### **-Linux Ubuntu:**

For this case you would have to download the Linux Ubuntu iso image from ubuntu.com website and have it on your device. When you open your virtual machine, you set out the name for the VM you wish to create, designate the folder in which you want to place the VM in and choose the iso file from your device. As shown here:
<img width="991" height="690" alt="Linux 1" src="https://github.com/user-attachments/assets/89591085-2d30-4eb1-896f-cb461061b06d" />

Next would be for you to set up your user name and password and for you to provide a host name as shown:
<img width="998" height="688" alt="Linux 2" src="https://github.com/user-attachments/assets/21961bb2-8ea1-4e52-b56d-b0cf826f40ec" />


## Hardware/Resources:

### **-Windows:**

How i decided to allocate resources to my windows 10 VM is shown through the following: 
<img width="993" height="691" alt="Windows 3" src="https://github.com/user-attachments/assets/a43253de-83b4-4d89-b356-7ccdce3fa136" />
<img width="997" height="688" alt="Windows 4" src="https://github.com/user-attachments/assets/e6ac5800-2895-49e0-b62f-624a0326603b" />
(This is due to the limitations of my hardware) 

As a minimnum when setting up windows 10 you would require at least 25GB of storage and about 4GB of ram but for  smoother experience it is recommended 8GB of ram would suffice. You can allocate more if you have larger resources. 

### **-Linux Ubuntu:**

How i decided to allocate resources to my Ubuntu VM is shown through the following:
<img width="993" height="689" alt="Linux 3" src="https://github.com/user-attachments/assets/94e6baba-af8c-45f0-addb-ba2e6811878f" />
<img width="994" height="693" alt="Linux 4" src="https://github.com/user-attachments/assets/f91b74d3-a612-4651-87cb-e60daa734f4b" />

As a minimum when setting up Ubuntu would be for you to have at least 20GB of storage and about 4GB of ram. You can allocate more if you have larger resources.


## Network Setup:

### **-Network Adapter Settings:**
<img width="973" height="638" alt="Screenshot 2026-09-01 140519" src="https://github.com/user-attachments/assets/83ced952-7a9f-43f8-a9b8-8d62d0c98da6" />
<img width="971" height="641" alt="Screenshot 2026-09-01 140535" src="https://github.com/user-attachments/assets/44f5dbfc-a272-4013-a29d-32ed368b423b" />

To create an isolated lab environment for testing and configuration, I configured both virtual machines to use a Host-Only Adapter. This networking mode creates a private network that exists solely between the host computer and the virtual machines, preventing interference with my physical home network while allowing the VMs to communicate freely with each other. The Host-Only adapter is ideal for this type of lab environment as it provides a controlled, secure space for practicing network configuration and troubleshooting without the risk of IP conflicts or exposing the lab to external threats. As shown in the screenshot, both VMs are attached to the same Host-Only network (vboxnet0), ensuring they reside on the same logical network segment.

### **-Static IP Configuration:**

<img width="1024" height="768" alt="VirtualBox_Windows A+_01_09_2026_13_21_52" src="https://github.com/user-attachments/assets/328fe4ea-c0ab-4b7c-a8a1-980fb23eb659" />
<img width="1280" height="800" alt="VirtualBox_Linux A+_01_09_2026_13_31_42" src="https://github.com/user-attachments/assets/4c0f6018-20d2-48b1-8e21-36bff4bac67c" />

To establish reliable and predictable communication between the two VMs, I assigned static IP addresses rather than relying on DHCP. Static addressing is a fundamental networking skill that ensures devices always have the same IP address, which is critical for servers, network printers, and any device that needs to be consistently reachable. I assigned the Windows VM the IP address 192.168.56.10 with a subnet mask of 255.255.255.0, and the Linux VM the IP address 192.168.56.20 with the same subnet mask.The screenshot demonstrates the manual configuration of the TCP/IPv4 properties, highlighting the IP address, subnet mask, and default gateway settings.
 
 ### **-IP Verification:**

<img width="1024" height="768" alt="VirtualBox_Windows A+_01_09_2026_13_39_19" src="https://github.com/user-attachments/assets/6a88a61c-3bfb-446f-bc29-67adf2211313" />
<img width="1280" height="800" alt="VirtualBox_Linux A+_01_09_2026_13_31_42" src="https://github.com/user-attachments/assets/1f62340a-16f8-422e-88eb-5487484132f4" />

After configuring static IP addresses, I verified the configuration using standard command-line tools to confirm that the settings were applied correctly. On the Windows VM, I used the ipconfig command to display the IP configuration, confirming the adapter is active and correctly assigned the static IP address 192.168.56.10. On the Linux VM, I used the ip addr command to verify the interface configuration, confirming the IP address 192.168.56.20 with a /24 subnet mask. Verification is a critical step in the configuration process, as it ensures the operating system has correctly applied the settings and the network interface is operational before proceeding to connectivity testing.

### **-Connectivity Testing:**

<img width="1024" height="768" alt="VirtualBox_Windows A+_01_09_2026_13_40_54" src="https://github.com/user-attachments/assets/9e75148f-98a2-4940-9c64-66a41eda2198" />
<img width="1280" height="800" alt="VirtualBox_Linux A+_01_09_2026_13_51_22" src="https://github.com/user-attachments/assets/68f76ee4-6414-4aaf-be62-e4f803101cac" />

To validate that the network was properly configured and both VMs could communicate, I performed connectivity testing using the ping utility.  I sent five ping requests from the Linux VM to the Windows VM using the command ping -c 5 192.168.56.10, which demonstrated successful communication with 0% packet loss. I then tested connectivity in the reverse direction from the Windows VM to the Linux VM using the command ping 192.168.56.20 on Windows, also achieving successful replies. The successful ping results confirm that both VMs are correctly configured on the same network, the static IP addresses are valid, and the network layer is fully functional between the two systems. This validates the entire network configuration process.

#### **Troubleshooting situation**

During initial connectivity testing, the Linux VM was unable to ping the Windows VM. This was caused by the Windows Defender Firewall blocking ICMP echo requests by default, which is a common security measure. I resolved this by enabling the pre-configured 'File and Printer Sharing (Echo Request - ICMPv4-In)' inbound rule in Windows Defender Firewall with Advanced Security. This allowed ICMP traffic while maintaining firewall protection for other ports. This troubleshooting experience highlighted the importance of understanding how firewalls impact network communication and the need to carefully manage security policies in a networked environment.



## User management:

### **-Creating local users: Windows**
<img width="1024" height="768" alt="VirtualBox_Windows A+_01_09_2026_15_34_20" src="https://github.com/user-attachments/assets/b7e9ddbb-58f2-47c7-929e-5563954e8c62" />

I created a local user account on the Windows VM using the net user command-line utility. This demonstrates my ability to manage local users through the command line, which is essential for administrative tasks and scripting.  I verified the account creation using net user [username] to confirm the account details.

### **-Creating local users: Linux ubuntu**

<img width="1280" height="800" alt="VirtualBox_Linux A+_01_09_2026_15_42_26" src="https://github.com/user-attachments/assets/6336472e-68c1-48dc-8f03-7b1f3204593d" />

On the Linux VM, I created a local user using the adduser command, which is the preferred interactive method on Debian-based distributions like Ubuntu. This command automatically creates the user's home directory and prompts for password and user information. I verified the user creation using the id command and by checking the /etc/passwd file.

### **-Setting file permissions: Windows**

<img width="1024" height="768" alt="VirtualBox_Windows A+_01_09_2026_16_20_03" src="https://github.com/user-attachments/assets/dc06762b-ba1f-41c3-ba05-4ba087c6e319" />

I configured NTFS file permissions on the Windows VM using the icacls command-line tool. I created a test folder and granted the newly created user Full Control permissions using icacls "C:\TestFolder" /grant Guest01:F /t. The /t flag applies the permissions recursively to all subfolders and files. NTFS permissions are the foundation of Windows file security, controlling which users can access, modify, or delete files and folders

### **-Setting file permissions: Linux Ubuntu**

<img width="1280" height="800" alt="VirtualBox_Linux A+_01_09_2026_16_28_06" src="https://github.com/user-attachments/assets/0a89eb7e-fa64-46e6-ad00-467d0f809e7d" />

I managed file permissions on the Linux VM using the chmod and chown commands. I created a test file, changed its ownership to the new user with chown, and set specific read/write/execute permissions using numeric notation with chmod.  I verified the configuration using ls -l, which displays the permissions in human-readable format."

#### **Troubleshooting Notes**

During permission configuration on Windows, I initially received an 'Access Denied' error when trying to modify folder permissions. This was resolved by running Command Prompt as Administrator, which is required for modifying NTFS permissions on system-protected folders. On Linux, I needed to use sudo for chown commands, as changing file ownership requires root privileges.




