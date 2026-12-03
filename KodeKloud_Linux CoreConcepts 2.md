Q1:
What is the init process used by this system?

Bob's password is caleston123


 **ls -l /sbin/init**

ls: list files and directories

-l: (long format) displays detailed metadata including file permissions, onwership, size, mod date and symbolic link targets.

/sbin/init: the first user-space process that linux kernel launches during boot to start and manage all other system services


**symbolic link: a file that acts as a shortcut or pointer to another file or directory stored elswhere on the system.**


**init process: the very first user-space program launched by the linux kernel during startup**


ANS: systemd



Q2:
What is the default systemd target set in this system?


**sudo systemctl get-default**


ANS: graphical.target



Q3:
Now, change the target to multi-user.target


**sudo systemctl set-default multi-user.target**


Q4:
What type of file is firefox.deb located at /root?


**sudo file /root/firefox.deb**


file: utility that examines a file's internal header and structure to determine what type of data is actually inside it.


Valid Debian package: If it is a legitimate .deb installer (for Ubuntu or Debian), it will output something like: Debian binary package (format 2.0), with control.tar.xz, data.tar.xz



ANS: Debian binary package file



Q5:
What type of file is sample_script.sh located at /root?


sudo file /root/sample_script.sh



ANS: Bash Shell Script



Q6:
You are asked to install a new third-party IDE (integrated development environment ) in the system.

Which directory is the recommended choice for the installation?

3rd party software is generally installed under the /opt directory.


ANS: /opt



Q7:
Which directory contains the files related to the block devices that can be seen when running the lsblk command?

Block Device or Device Node files are located under /dev directory

Block Device: is a storage hardware component or virtual volume that reads and writes data in fixed size chunks called blocks and allows random accesss to any spot on the drive.


Device Node: a file inside the /dev directory that acts as an interface between your programs and hardware device or kernel driver.
Not the same a firmware. This interacts with harware as a gateway for software, it is not pysically installed on a piece of harware for functions.


ANS: /dev



Q8:
What is the name of the vendor for the Ethernet Controller used in this system?

sudo lshw

lshw: utility that scans your machine and prints detailed info about its physical and virtual hardware.
SAME AS SYSTEM INFO on WINDOWS



ANS: Intel Corporation

end
