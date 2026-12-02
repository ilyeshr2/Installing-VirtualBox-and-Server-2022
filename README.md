<H1>Lab 1: Installing VirtualBox and Server 2022</H1>

In this lab, we will go step by step through how to install and configure **VirtualBox** and **Windows Server 2022**.

<H2>Objectives</H2>

We want to imitate a professional enterprise IT infrastructure, ideal for practicing administrative tasks and learning server management techniques.



<H2>Documentation</H2>

To start, we’ll download VirtualBox from the official website at https://www.virtualbox.org/wiki/Downloads. Since I’m using a Windows PC, I will be selecting the version for Windows hosts.

1. <p align="center">
   <img src="media/virtual-box-download.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

Next, we’ll download Windows Server 2022 from the official Microsoft Evaluation Center at https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022.

2. <p align="center">
   <img src="media/WinSer2022.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

download the ISO which will be the 64-bit edition (English).

5. <p align="center">
   <img src="media/WinSer2022-dow.png" height="100%" width="100%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

After everything has finished downloading, we can launch VirtualBox and begin configuring the settings for Windows Server 2022. Once VirtualBox is open, navigate to the "Machine" tab at the top and select "New" to create a new virtual machine.

6. <p align="center">
   <img src="media/virtual-box-new-machine.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

First, we’ll name our virtual machine "ws2022"  Next, we’ll locate the ISO image in our Downloads folder. To do this, click the dropdown menu under "ISO Image" and select "Other." From there, we can browse to the Downloads folder and select the Windows Server ISO.

7. <p align="center">
   <img src="media/Select-ISO.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

8. <p align="center">
   <img src="media/Select-ISO1.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
   <br />
   <br />


9. <p align="center">
   <img src="media/Select-ISO3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
   <br />
   <br />

Next, click on "Skip Unattended Installation." (because we want want full control) Then, proceed to configure the hardware settings for the virtual machine.


10. <p align="center">
    <img src="media/Skip-Unattended-Installation.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

By default, the base memory is set to 2048 MB, which should be sufficient for running the virtual machine. However, since our computer has 32 GB of RAM, we can allocate around 6 GB (or 6081 MB) for our virtual machine home lab. To check how much RAM your PC has, you can either search for "About your PC" or open Task Manager and navigate to the "Performance" tab, where the total RAM will be displayed.

11. <p align="center">
    <img src="media/RAM.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

For the “Hard disk” configurations everything should be good, just make sure we have “Create a Virtual Hard Disk Now” then click “Finish”. 

12. <p align="center">
    <img src="media/hard-disk.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

Now, we’ll boot up the virtual machine by clicking the "Start" button. A prompt for the Microsoft Server Operating System Setup will appear. Click "Next," then select "Install Now" to begin the installation process.

13. <p align="center">
    <img src="media/Boot-windows.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />


14. <p align="center">
    <img src="media/Boot-windows2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

In the operating system selection screen, choose "Windows Server 2022 Standard Evaluation (Desktop Experience)," then click "Next" to continue.

15. <p align="center">
    <img src="media/Boot-windows3.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

Accept the terms and click "Next." In the next step, when prompted to choose the type of installation, select "Custom" to proceed.

16. <p align="center">
    <img src="media/Boot-windows4.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />


17. <p align="center">
    <img src="media/Boot-windows5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

Click "Next," and the installation of Windows Server will begin.

18. <p align="center">
    <img src="media/Boot-windows6.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

19. <p align="center">
    <img src="media/Boot-windows7.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

Create a password for our account “Administrator”.

20. <p align="center">
    <img src="media/Boot-windows8.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

Click on Ctrl + Del After entering your password, you can log into your Windows Server 2022 account as the administrator.

21. <p align="center">
    <img src="media/Boot-windows9.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />

22. <p align="center">
    <img src="media/Boot-windows10.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
    <br />
    <br />


Congratulations we have now successfully installed Windows Server 2022 and Virtual Box!

[Next Lab 2 : Renaming Windows Server 2022 and Installing Active Directory]()

















