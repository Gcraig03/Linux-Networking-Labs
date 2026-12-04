Q1:
What is the status of the sample.service unit?


sudo systemctl status sample.service



ANS: Inactive(Dead)



T1:
Try starting the service.
Does it start?


sudo systemctl start sample.service


ANS: No



Q2:
Why did the service fail?


sudo journalctl -u sample.service


journalctl: utility used to querey and read logs collected by systemd journald.

-u: narrows log 

Journald: the background system service that collects, structures, and stores log data from across the system. It is a hub that captures everything, instead of applications writing to individual files.

ANS: No execstart command defined


T2:
Update the [Service] section


Set the ExecStart to run the script /bin/bash /root/sample_script.sh.
Once done, start the service.


**Sudo nano /etc/systemd/system/sample.service**

**/etc/systemd/system/:** directory where admins place custom unit files.


set **ExecStart=/bin/bash /root/sample.script.sh** in [Service] section

**ExecStart:** directive in most .service files that specifies the primary command or executable to launch


**/bin/bash:** explicitly invokes the Bash inerpreter. Means the script will run even if it lacks executable permissions.




**/bin:** direcory that holds essential executable programs needed for the system to boot and run basic commands.



**Sudo systemctl daemon-reload**



**sudo systemctl start sample.service**



Optional command: sudo systemctl edit sample.service or sudo systemctl edit --full sample.service
These commands reload the unit files.



T3:
Inspect the status of the service now.
What is the status?


**sudo systemctl status sample.service**


ANS: Active (running)




T4:
Enable this service now so that it will be started automatically after a reboot for multi-user.target


Do not reboot the lab machine to test it, because a reboot erases the changes made in this lab.



**sudo systemctl enable sample.service**




T5:
Now, update the service to ensure that it restarts when stopped for any reason.


Use the Restart=always directive.



sudo nano /etc/systemd/system/sample.service


edit [Service]:  Restart=always


T6:
Try and restart the service now.

If you changed the unit file with a text editor, systemctl prints a warning. What is the fix?


ANS: Reload the Unit



T7:
Reload the file

sudo systemctl daemon-reload


T8:
How would you check the errors encountered earlier when the sample service did not have a valid ExecStart setting?


ANS: sudo journalctl -u sample.service


To make a terminal imply sudo to commands:
sudo -i - login shell
sudo -s - non-login shell
sudo su - older alternative that switchse users to root using sudo.