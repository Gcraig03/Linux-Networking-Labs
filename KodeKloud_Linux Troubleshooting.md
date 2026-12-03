Problem:

Bob needs your help to get his app ready in time for the client presentation!





His app is ***working perfectly on his own laptop***, but while **transferring the code to the *Dev servers***, things are **not working** as expected!



Wherever required, use **sudo** to run commands as the **root user**. Bob's password is **caleston123.**





Info 1:



Here is a simple architecture diagram of the implementation. This is a two-tier application.





The web server is hosted on devapp01.



The database (DB) server is hosted on devdb01.



Bob's laptop, caleston-lp10, connects to both servers over Secure Shell (SSH) on port 22, and the web application on devapp01 connects to the PostgreSQL database on devdb01.



Bob has done his bit when it comes to the code. Everything is set up to work properly.



***All you need to do is to fix some of the things he has missed while migrating the code and the database on the DEV servers.***



Task 1:

Copy the file **caleston-code.tar.gz** from **Bob's laptop to Bob's home directory** on the webserver **devapp01**





A. check current path and list the files



***pwd: checks current path***



***ls: lists files in path***





B. Copy the archive to Bob's home directory on devapp01



scp: Copy's file over SSH



**scp caleston-code.tar.gz bob@devapp01:~/**



~/: is the home directory of Bob on the remote server /home/bob



popup will appear asking about authentication: type **yes** when prompted and enter password.





TASK 2:



On the devapp01 webserver, extract the copied archive into the /opt/ directory. The archive already contains the caleston-code directory, so do not create it first.



The password for the devapp01 webserver is caleston123.





Ensure that after extraction, the path /opt/caleston-code/mercuryProject/ exists. You can verify this using:



ls /opt/caleston-code/mercuryProject





A. Use the ssh command to connect to devapp01. When prompted, enter password.



**ssh bob@devapp01**



B. use sudo tar with the -C /opt/ option to extract the archive straight into /opt/



**sudo tar -C /opt/ -xvf caleston-code.tar.gz**



**-C: changes directory**

**tar: combines multiple files and directories into a single archive file and extracts them**

**-v : verbosely lists files processed**

**-f : use archive file or device ARCHIVE**

**-x : extract files from an archive**







C. After extraction, verify that /opt/caleston-code/mercuryProject/ exists



ls /opt/caleston-code/mercuryProject/



It is not nested. Success!





TASK 3:



Delete the tar file from devapp01 webserver.



check present directory



**rm: deletes or "removes" a file**





*rm -rf caleston-code.tar.gz*



**-r: removes directories and related contents**



**-f: forces and ignores nonexistesnt files/arguments**



We want to remove not only the file, but its directories as well, and the -f pushes past the permissions gate we would encounter.





TASK 4:



Make sure that the directory is extracted in such a way that the path /opt/caleston-code/mercuryProject/ exists on the webserver.



Use the ls command to check that the required files are available in the /opt/caleston-code/mercuryProject/ directory





the file **/opt/caleston-code/mercuryProject/** does exist on devapp01





Queston 1:



For the client demonstration, Bob has installed a PostgreSQL database on devdb01.



Please SSH into the database devdb01 and verify the status of the postgresql.service.



What is the current state of the DB?



**ssh devdb01**



**sudo systemctl status PostgreSQL**



system in Inactive(dead)



systemctl: inspect and control services/units managed by system



status: quiereis system for a readable summary of status



PostgreSQL: open source object-relational database management system (ORDBMS). It stores, organizes, and retrieves structured and semi-structured data for applications, websites, and analytics platforms using SQL.



SQL: standard programming/query language used to store, retrieve, update, and manage data inside (RDBMS). it helps write a declarative statement detailing what data you want or what to change about it.



TASK 5:

On the devdb01 database server, add the following entry to the end of the file /etc/postgresql/16/main/pg\_hba.conf:



host all all 0.0.0.0/0 md5



This will allow the web application on devapp01 to connect to the PostgreSQL database on devdb01.



**sudo nano /etc/PostgreSQL/16/main/pg.hba.conf**

added host all all 0.0.0.0/0 md5 to file

saved and checked config with **cat**

**host: applies to TCP/IP network connections
all: applies to every database on the postgresql server
all: applies to every database user account
0.0.0.0/0: allows connection attempts from any IPv4 address on the internet or local network
md5: Requires a password hashed with MD5**



TASK 6:
Start the PostgreSQL database on the devdb01 server. You can use either postgresql or postgresql.service as the service name; both refer to the same unit.

**sudo systemctl start postgresql**

run **pg\_lsclusters**

**pg\_lsclusters is a tool that automatically scans /etc/postgresql/ and displays active processes.**
this tool needs no prerequisites to run.

status says **online**

it is running on port 5432



Task 7:
Back on the devapp01 webserver, attempt to start the web application:



Navigate to the directory /opt/caleston-code/mercuryProject.



Run the command:

python3 manage.py runserver 0.0.0.0:8000



Was the command successful? Did the application load up?



the application did not load



**CTRL C** returns user to bash prompt



python3 manage.py runserver 0.0.0.0:8000:
launches Django's built in development web server and makes your web application accessible from external devices on port 8000.



Python3: runs script using python 3.

Manage.py: Django's command line utility file located in the root folder of your django project.



Runserver: subcommand that starts a lighweight local web server for testing and development.



0.0.0.0: tells Django to listen on all network interfaces on your machine.



:8000 - sets TCP port number that browsers and clients must connect to.



Django: A free open source python web framework used to build websites and backend web applications quickly.



Question 2:
Why did the command not work?



ANS: connection refused to DB on 127.0.0.1, port 5433



TASK 8:
It appears that Bob did not configure his app to connect to a postgres database running on a different server.

That explains why things are working on his laptop and not in the DEV servers.

It also appears that he is using the wrong port for postgres!



Find the file in the directory under /opt/caleston-code that has a string matching DATABASES = {.


Replace the value localhost with devdb01.
In the same file, fix the postgres port to match the port being used on devdb01.


Edit the file with sudo and the editor you prefer, vi or nano. Bob's password is caleston123.



**grep -ir "DATABASES = {" /opt/caleston-code/**



**grep: search**
**-i: ignore case distinctions in patterns and data**
**-r: like --directories=recurse**
**"DATABASES = {" : this is the test string we are searching for. the quotations make sure that all characters within them are searched as a single phrase.**
Then add target directory to begin search.



**sudo nano /opt/caleston-code/mercuryProject/mercury/settings.py**



when you open the file, navigate to DATABASES section and change the port to 5432. Its currently 5433, which is why the connection failed.
Host: devdb01 - was localhost



**save: CTRL O, enter, CTRL X**



TASK 9:
Now that has been set up, change the ownership of ALL files and directories under /opt/caleston-code to user mercury.

The mercury user already exists on devapp01.



**sudo chown -R mercury /opt/caleston-code**

**chown: change ownership**
**-R: recursive, so all files under the selected directory. - chown uses -R, grep uses -r**
mercury: user
add target directory at the end.



**sudo find /opt/caleston-code ! -user mercury**



**Recursively: means to repeat an action down through a folder and every subfolder inside it, to the deepest level.**



TASK 10:
Great! Everything is now set to restart the application.

On the devapp01 server, please follow these steps to restart the web application:

Navigate to the project directory:
**cd /opt/caleston-code/mercuryProject**


Activate the virtual environment:
**source ../venv/bin/activate**

**Source: a shell command that reads and executes a script directly inside your current shell. Required so the environment changes remain after run finishes.**

**venv/bin/activate: the path to activation script.**



Apply the database migrations:
**python3 manage.py migrate**

**Migrate: Django subcommand, checks for any unapplied migration files and executes the corresponding SQL commands against your database.**


**Migration files: python scripts that define dtatbase changes**


Start the application:
python3 manage.py runserver 0.0.0.0:8000





TASK 11:
First, stop the application that you started in the previous step: press Control + C in the terminal where it is running. The new service needs port 8000.



Then, create a new systemd service called mercury.service with the following requirements. Put each setting in the section shown next to it:

Description (\[Unit] section): Project Mercury Web Application.
WorkingDirectory (\[Service] section): /opt/caleston-code/mercuryProject/.
ExecStart (\[Service] section), the command to run: /usr/bin/python3 manage.py runserver 0.0.0.0:8000.
Restart (\[Service] section): on-failure.
User (\[Service] section), the user to run it as: mercury.
WantedBy (\[Install] section), the target to enable it for: multi-user.target.

Create the unit file under:
/etc/systemd/system/mercury.service
Once done, enable and start the mercury.service.



/etc/systemd/system: standard linux directory where system admins store custom service config giles.

[Unit]
Description=Project Mercuy Web Application       

[Service]
WorkingDirectory=/opt/caleston-code/mercuryProject
ExecStart=/usr/bin/python3 manage.py runserver 0.0.0.0:8000 
Restart=on-failure
User=mercury

[Install]
WantedBy=multi-user.target

**sudo systemctl daemon-reload**
**command forces systemd to re-read all service config files on disk ensuring any changes made are loaded into memory.**

**daemon-relaod: scans for newly created, edited, or deleted .service files and updates the systemds internal cache.**


**sudo systemctl enable --now mercury.service**


**--now: combines enable and start into one command**


**sudo systemctl status mercury.service**


You can now visit the website for Caleston Technologies!




Hello World!