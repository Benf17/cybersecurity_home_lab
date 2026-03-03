# User Tasks:


## sudo su root

### This command line is to switch to the root user. Root is the user who has access to all system settings. It is the most powerful user since it can add, remove, update any file, user, applications, among many other things.In addition, we can break this command line and give a brief explanation of each part.

* **`sudo (SuperUser Do):`** command that allows a permitted user to act as the superuser(root) or other user.
* **`su (Substitue User):`** this command together with sudo, allows you to switch between particular users. It is important to note that you will need that user's password to execute the switch.

![Prompt of sudo su root](screenshots/root.png)

## useradd/adduser

### These commands create a new user on the system, but there is a difference between the two: **`useradd`**, known as a low-level command, creates the user but does not create a home directory, password, or additional details, nor does it assign the shell to the user. **`adduser`**, known as a high-level command, is a Perl script that uses **`useradd`**, but this command is more friendly to use, as it automatically creates a home directory, assigns the shell, and creates a password for the user, along with more details. In addition, as you can see in the image below, it will let you know if your password is weak.

![useradd/adduser command](screenshots/useradd.png)

## su sally 

### As you can see in the image below, since we are in user root, we can switch to any user in the system without needing their password.

![switching to user sally](screenshots/sally.png)

## usign **`adduser`** with user sally

### The following image shows us that we cannot create a new user using a normal user, even using sudo. Why? Because to create a new user, we must be root or have sudo privileges. The **`root`** user or a user with sudo privileges could grant sudo to another user, but this must be used with caution, as we do not want a malicious user to have access to those privileges, as it could be dangerous. 

![creating a user wiht a normal user](screenshots/7.png)

## exit and userdel

### The primary use of **`exit`** is to log out the current user, return to the user level, or terminate the terminal session. It can also be used to stop a script at a specific point. **`userdel`** is used to remove an user from the system, but it will not delete everything related to the user, such as the home directory (if it exists).

![use of exit and userdel](screenshots/8.png)

## sudo passwd 

### This command allows to change the password for the specified user. First, it asks for the password of the user who is executing the change, and then it will prompt to change the password. 

![use of sudo passwd](screenshots/9.png)

## Why is not a good practice work as root all the time?

### Stay logged in as root could be dangerous for many reasons, so let's summarize some of them. While you are root, you can do anything and the system will do it without hesitation, and therein lies real problem: the system will blindly trust you. As humans, we can make mistakes, and an incorrectly written command could lead to a potential lost of data or changes to data that should not be modified. Another problem could be related with malware: if you run a script, download a file or application, or simply browse the internet as root, any malicious program that runs will infect the whole system and take the whole control of it; if you run malware as a normal user, the damage could be severe. In addition, if everyone works as root, it could be impossible to keep track of who makes changes or mistakes. Therefore, being logged in as root all the time is not a good practice in cybersecurity or in general, the best way to handle that is sudo, just be careful about who you grant those priviliges to.

## id

### Use this command to display your user ID, group ID, and the groups you belong to.

![use of id command](screenshots/10.png)


# Group Tasks:

## What groups does a default ubuntu user belong to?

### These are the following groups that a default ubuntu user belong to:

* **`(default user):`** manage personal files.
* **`adm`** used to read log files and for system monitoring tasks.
* **`cdrom`** used to access the CD-ROOM unit and mount, unmount, or read any optical drive.
* **`sudo`** allows to run commands with root priviliges.
* **`dip`** used to initiate and manage moden-based connections
* **`plugdev`** used to manage and mount external connections connected through USB.
* **`users`** allows to exchange files between all the users in the system without root privileges.
* **`lpadmin`** used to manage and configurate printers.

![use of id command](screenshots/11.png)

## sudo usermod -aG sudo [user]

### This command is used for grant root priviliges to a specified user. As we stated befor, this must be used with caution because an user with sudo power can do anything.

![grant sudo to an user](screenshots/12.png)

## Once the user obtains sudo privileges, they can freely create a new user. They will be prompted for their password, and if everything goes well, they will be asked to enter another command.

![creating a new user](screenshots/12.1.png)

## Then, you can check if the user was created and exists in the system with **`cat /etc/passwd`**.

![checking for the user list](screenshots/12.2.png)

## **`sudo groupadd [group_name]`**

### This command is used to create a new group with the specified name and will create a unique identifier (GID) for that group. Groups are very useful if you want to grant certain permissions to multiple users. Instead of granting permissions to each user individually, you can grant those permissions to the group and add those users to the group so that they can have the group's permissions.

![creating a new group](screenshots/14.png)

## **`sudo usermod -aG [group_name] [user_name]`**

### We show above how to add an user to the sudo group and get sudo powers, if we want to add an user to another group, we will use the same command but insted of sudo groupd, we specified the group name that the user will be added to.

![adding an user to a group](screenshots/15.png)

## What are the ways to see what groups does an user belongs to?

* **`groups [user_name]`** this is the most simple way to see what groups an user belongs to, it will output the name of the groups.

![using groups command](screenshots/16.1.png)

* **`id [user_name]`** this is the professional way since it will show you which is their primary group and id, also the secondaries groups with their id's.

![using id command](screenshots/16.2.png)

* **`getent group | grep [user_name]`** 

![using getent group | grep [user_name] command](screenshots/16.3.png)


# Permissions and Access Control Lists:

## mkdir [directory_name]

### This command is used to create a new directory(folder).

![usage of mkdir command](screenshots/17.1.png)

## ls -ld [directory_name]

### this command is used to see who is the owner and the group owner of a directory along with the permissions it have. The red part is the owner and the green part is the group owner. The yellow part shows the permissions that the owner, group owner and other have, lets break it down:

* **`d`** this means that it is a directory
* **`rwx`** these next 3 letter are the owner permissions, they can read, write and execute files from the directory.
* **`rwx`** these next 3 letter are the group owner permissions, they can read, write and execute files from the directory.
* **`r-x`** and these 3 last letters are the permissions for other user, they can read and execute, but not write in the directory.

![ls -ld command](screenshots/17.2.png)

## Creating a new bash file and ouput "Hello World!"

### You can create a bash file using the **`nano [file_name]`** command as the image below. 

![](screenshots/18.1.png)

### It will then open an editor where you can write the code to be execute, in this case we just want to print "Hello World!". See image below for the code. You save your changes with ctrl^ o, press enter and then ctrl^ e to exit the editor.

![](screenshots/18.2.png)

### In order to run the bash file, you must give the permission to be executed first: **`chmod +x hellloWorld`**. Then you can run it with the **`./helloWorld`** command, just as image below.

![](screenshots/18.3.png)

## Check what are the permissions for a file

### In order to check the permissions for the owner, group owner and other for the file we just created, we can use the following command **`ls -l helloWorld`**. As you can see in the image below, both owner and group owner can read, write and execute in the file, but for others users, they can only read and execute.

![](screenshots/19.png)

## Using `getfacl` command
 
### This command is used to get a more detailed permissions of a file or directory.

![](screenshots/20.png)

## Using `setfacl` command

### This command is used to grant permissions to a specied user or directory without changing the owner or group owner permissions. As shown in the image below, we can see that `rw` permissions were succesfully grant it to sally.

![](screenshots/21.png)


