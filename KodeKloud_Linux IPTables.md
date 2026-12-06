Intro:

You will use iptables, the Linux packet-filtering firewall, to control which traffic the servers in a small development environment accept and send. The next screen shows how the servers are connected, and the tasks start after it.



The terminal opens as bob on Bob's laptop, caleston-lp10. From there, you connect to each server over Secure Shell (SSH) as the user bob.

Bob's password is caleston123 on every host. Enter it whenever ssh or sudo asks for a password.

Changing firewall rules needs root privileges, so run iptables with sudo or from a root shell.



Intro to T1:

Below is the simple architecture diagram of the implementation, which represents a two-tier application.



**Bob's laptop is caleston-lp10 (10.244.30.153).**



**The web server is hosted on devapp01 (10.244.225.161).**



**The database server is hosted on devdb01 (10.244.102.188).**



**The software repository is hosted on caleston-repo-01 (10.244.102.152).**



The Internet Protocol (IP) addresses in parentheses are assigned when the lab starts and change from one lab session to the next, so always use the addresses shown here and in the tasks. From Bob's laptop, you can reach each server by its hostname, for example, ssh bob@devapp01, and you can look up the address of any host with 



**getent hosts <hostname>**.



Here are the connectivity requirements:



SSH access must be enabled from Bob's laptop to both the web and database servers.

***The Web Server must be accessible from Bob's laptop over Hypertext Transfer Protocol (HTTP) on port 80.***

The Web Server should have access to the Software Repository server on ***port 80.***







T1:

The servers do not have iptables installed yet. Install it on both devapp01 and devdb01.



Bob's laptop (caleston-lp10) does not need iptables; every iptables command in this lab runs on one of the servers.





Instructions:



SSH into each server as the user bob (password: caleston123).



Switch to a root shell so that you do not need sudo for every command. If sudo asks for a password, enter caleston123.



Update the package list.

Install iptables.

(Optional) Verify the installation.





to exit root shell: exit



**ssh (server name)**



**run sudo -s**



apt: advanced package tool - default package manager used to install, update, and remove software.



**run:**

**apt update**

**apt install -y iptables**



**-y: automatically answers yes to prompts**



**iptables: standard command line utility used to configure kernel firewall rules (filtering, blocking, or forwarding network traffic)**



finish this on all servers



T2:

Check if there are any existing iptables rules configured on either the Web Server (devapp01) or the Database Server (devdb01).



Instructions:



SSH into both devapp01 and devdb01 as the user bob (password: caleston123).

List the current iptables rules on each server.



**sudo iptables -L**



**-L: List the rules in a chain or all chains**



**basically lists all active rules in the chain.**



Determine whether any rules are present.





ANS: No





T3:

On the Web Server (devapp01), add incoming firewall rules to permit SSH and HTTP connections from Bob's Laptop.



Bob's Laptop IP address: 10.244.30.153.



Instructions:



SSH into devapp01 as the user bob (password: caleston123).



Add iptables rules to allow:

SSH (port 22) from Bob's Laptop.



HTTP (port 80) from Bob's Laptop.



Use the correct source IP address and destination ports.



Note: Always add ACCEPT rules for allowed traffic before adding any DROP rules to avoid losing your connection.



Note: If you add a rule that blocks all traffic or port 22, your SSH session freezes. A safety script on the servers removes such rules within about 15 seconds. Wait, reconnect with ssh bob@devapp01, and add the rule again with a specific port.





ssh devapp01



**sudo iptables -A INPUT -p tcp -s 10.244.30.153 --dport 22 -j ACCEPT**



**sudo iptables -A INPUT -p tcp -s 10.244.30.153 --dport 80 -j ACCEPT**





**-A INPUT: Appends -A the rule to the bottom of the INPUT chain (incoming traffic destined for this server)**



**-p tcp: Matches only TCP protocol packets**



**-s (ip): Matches traffic coming from this source (-s) IP address.**



**--dport 22: Matches traffic aimed at destination port (--dport) 22 (SSH port)**



**-j ACCEPT: Jumps(-J) to the ACCEPT target, letting matching packets pass through.**



**DROP (-j DROP): tells the firewall to silently discard a network packet without sending any reply or error message back to the sender.**



***To the person or device trying to connect, it looks as though your server doesn't exits or is completely offline.***



check:

**iptables -L INPUT -n -v**





T4:

On devapp01, configure outgoing firewall rules as follows:



**Permit outgoing access to:**

**Port 5432 (PostgreSQL) on devdb01 (10.244.225.113).**



**HTTP (port 80) on caleston-repo-01 (10.244.85.140).**



**Block all other outgoing traffic to HTTP (port 80) and HTTP Secure (HTTPS, port 443) on any destination.**



Instructions:



SSH into devapp01 as the user bob (password: caleston123).



Switch to a root shell so that you do not need sudo for every command. If sudo asks for a password, enter caleston123.



Add the ACCEPT rules for the specific destinations and ports before adding the DROP rules.



Add the DROP rules for outgoing HTTP and HTTPS traffic. You can use one rule per port or a single rule that covers both ports.



Verify the rules are in the correct order: ACCEPT rules should come before DROP rules.



Note: If you add a rule that blocks all traffic or port 22, your SSH session freezes. A safety script on the servers removes such rules within about 15 seconds. Wait, reconnect with ssh bob@devapp01, and add the rule again with a specific port.





**iptables -A OUTPUT -p tcp -d 10.244.102.188 --dport 5432 -j ACCEPT**



**iptables -A OUTPUT -p tcp -d 10.244.102.152 --dport 80 -j ACCEPT**



**iptables -A OUTPUT -p tcp --dport 80 -j DROP**



**iptables -A OUTPUT -p tcp --dport 443 -j DROP**





**-A: append to chain**



**-d (ip): matches traffic headed toward this destination (-d) IP address.**



**--dport 5432: Matches traffic aimed at destination port (--dport) 5432, which is the default port for PostgreSQL.**



**-j ACCEPT: Jumps (-j) to ACCEPT, permitting the outbound traffic to leave the server.**





**Chain: is an ordered list of firewall rules that network packets pass through and get checked against one by one, from top to bottom.**





***Optional:*** 

**iptables -A OUTPUT -p tcp -m multiport --dports 80,443 -j DROP**



**Writes both DROP rules at the same time.**





**Check:**

&#x20;**iptables -L -v --line-numbers**





T5:

On devapp01, add an OUTPUT rule at the top of the chain to allow HTTPS (port 443) connections to github.com.





Instructions:



SSH into devapp01 as the user bob (password: caleston123).



Switch to a root shell so that you do not need sudo for every command.



If sudo asks for a password, enter caleston123.



Insert the rule at the top of the OUTPUT chain to allow outgoing HTTPS traffic to github.com.



Note: iptables looks up the address of github.com once, when you add the rule, and stores the IP address rather than the name.

Listings such as iptables -L -n therefore show an IP address, and iptables -L without -n may show a different name for that address.



**-I: adds to the top of the chain. It will pass through this first as apposed to -A. This will ensure the rule will take presidence over any DROP rules.**



**sudo iptables -I OUTPUTA -p tcp -d github.conm --dport 443 -j ACCEPT**



Success! Lab Complete!







