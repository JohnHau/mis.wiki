
https://linuxhint.com/use-rc-local-on-ubuntu/


How to Use rc.local on Ubuntu
1 year agoby [Kalsoom Bibi](https://linuxhint.com/author/kalsoombibi/)
The systemd service rc-local.service always exists, and if rc.local resides and is executable, it is immediately pulled into multi-user.target. On systemd, synchronization with /etc/rc.local is provided by using a specific service called rc-local.service.  While starting the Linux system, we can activate rc.local shell script functionality in systemd. Developers and Linux sysadmins have traditionally been using the shell script /etc/rc.local to call further scripts or commands once all services have been loaded. When Linux init switches to a multiuser runlevel, /etc/rc.local is usually called at the ending. However, in systemd, /etc/rc.local functionality is disabled by default. We may need to conduct a task on system startup while working on Linux systems, but maybe we do not want to go through the process of setting up sophisticated init scripts for the given task. Using /etc/rc.local in such instances may show to be beneficial and even essential. If the job consists of simply running a code or command which does not attempt to change the system’s networking or application service configuration, it should be evaluated for inclusion in /etc/rc.local. In this guide, we will cover the usage of rc.local along with how to enable it in the Ubuntu 20.04 Linux system.



Pre-requisites
Following are the requirements that need to be fulfilled before the implementation of this article.

Ubuntu 20.04 system installation and configuration
Sudo user rights
Strong internet connection
Method to enable and use /etc/rc.local on Ubuntu
To enable /etc/rc.local on Ubuntu 20.04, you have to follow all the steps described in this guide. You have to open the shell in the Ubuntu 20.04 system by either checking in the “Application” or utilizing the “Ctrl+Alt+T” shortcut key.



Initially, you have to create a file, i.e., rc.local file, in your system with the help of the following displayed command.

 $ sudo nano /etc/rc.local

![image](https://user-images.githubusercontent.com/43105907/184060697-4802f617-d4e9-45e7-a837-8211d7c9bee1.png)



As we have used the keyword “sudo” in our command, we have to provide the password of the sudo user for file creation.  Now we have to verify the status of the rc.local file. To verify the status, run the below-displayed command on the terminal window of your Ubuntu 20.04 system





sudo systemctl status rc-local
![image](https://user-images.githubusercontent.com/43105907/184060586-f4c2192c-ff1d-4fa2-b2bb-b9c48a38863d.png)


The output will be almost the same as displayed in the above screenshot, and if you want to enable /etc/rc.local, you have to execute the flowing listed command displayed in the screenshot.

![image](https://user-images.githubusercontent.com/43105907/184061237-cf667648-a38f-4002-ba03-5ef860a3722e.png)


The output might come up with the same as displayed above and has some sort of error. As you will see in the aforementioned screenshot, there is no [Install] part in the unit file. As a result, Systemd is unable to enable it. First, we must create a file by running the command below.



$ sudo nano /etc/systemd/system/rc-local.service

![image](https://user-images.githubusercontent.com/43105907/184061435-acbe355e-0874-44d5-98d1-9de89239269b.png)

After executing the command, the created file will be opened automatically as shown in the attached image. Initially, there will be no content in the file. You have to insert the same content that is shown in the below image.




![image](https://user-images.githubusercontent.com/43105907/184061477-5e4aa4f8-b6be-4055-aa75-42b8fcbb2022.png)



Save the file using “Ctrl+S” and quit it using the “Ctrl+X” shortcut key. To ensure that the /etc/rc.local file is executable, perform the following command on the terminal of Ubuntu 20.04.

$ sudo chmod +x /etc/rc.local


![image](https://user-images.githubusercontent.com/43105907/184061529-3e0c7c10-2ba2-4fb3-a347-67ba27cc4943.png)



There will be no output displayed after the execution. Beginning with Ubuntu 16.10, the /etc/rc.local file is no longer included. The following appended command can be used to create the file.

$ printf '%s\n' '#!/bin/bash' 'exit 0' | sudo tee -a /etc/rc.local

![image](https://user-images.githubusercontent.com/43105907/184061568-b30849ee-44e3-4082-961a-ab4b1f0f6679.png)


The output will be almost the same as shown in the above-attached screenshot. Now, we have to enable service by using the below-displayed command.

$ sudo systemctl enable rc-local

![image](https://user-images.githubusercontent.com/43105907/184061615-602401af-3394-44ef-bd6f-b7195b51db49.png)



The output of the command will be alike to the one displayed above. Now the time has come to start the service with the help of the following listed command.


$ sudo systemctl start rc-local.service

![image](https://user-images.githubusercontent.com/43105907/184061652-ccb5c9f8-7145-4c79-bfab-5d6ad5a1822d.png)




The command will start the service effectively. You can confirm the status by the execution of the following command.

$ sudo systemctl status rc-local.service

![image](https://user-images.githubusercontent.com/43105907/184061677-bfe69da9-bd46-4ccf-8e6a-82a3dfeb4a17.png)



The status is now highlighted in the image as “Active“.

Conclusion
In this guide, we have covered what the /etc/rc.local file is and how and when to utilize it. We have explained to you the method to enable it and use it in Ubuntu 20.04 Linux system. We hope you found this guide to be informative for your work.










