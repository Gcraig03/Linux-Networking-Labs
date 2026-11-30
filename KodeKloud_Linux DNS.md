1\. **What is the IP address of the DNS Server used in this system?**



Run cat /ect/resolv.conf

\-nameserver - "ip address" is DNS



ANS: 10.96.0.10



2\. Which file is responsible for host file-based DNS resolution?





cat /etc/hosts





ANS: /etc/hosts



3\. What is the configuration file used for the DNS Server?



cat /etc/resolv.conf



ANS: /etc/resolv.conf





4\. Change the DNS Server to Google's DNS which is 8.8.8.8.





Note: bob's password is caleston123.





Switch to superuser:

***sudo su***



edit file with NANO command:

***nano /etc/resolv.conf***



update nameserver ip to: ***8.8.8.8***



***ctrl X*** to save



***Y*** to confirm



check file config with

&#x20;***cat /etc/resolv.conf***





5\. What is the current order utilized by the system to resolve an IP address?



Please examine the contents of the /etc/nsswitch.conf file.



***grep*** searches a file and populates with any lines containing the key word. this time it is ***hosts***.



***grep hosts /etc/nsswitch.conf***



ANS: /etc/hosts file, then DNS





6\. Change the order of resolution to DNS first and then hosts.



edit file with ***nano /etc/nsswitch.conf***



edit file to reflect| ***hosts: dns files***



save file



check config





7\. Which **search** domain is configured in this system ?



Inspect the DNS configuration file.



cat ***/etc/resolv.conf***



look for **search**



ANS: ***caleston.ca***







