1. **Which IP addresses are assigned to Bob's Laptop on its primary network interfaces ?**



*ip a*: shows network interfaces in layer 3 / ip addresses linked to the interfaces.



inet

eth0



***ANS: 10.244.77.169***



2\. **What is the name of the interface that has the IPs (from the previous question) address assigned?**



***ANS: Eth0***







3\. **What is the default gateway configured in the system?**



*ip r:* displays default gateway and interface



***ANS: 169.254.1.1***





4\. **Inspect the interface eth0 on caleston-lp10, is it UP?**



Note: Bob's default password: caleston123



*ip link:* shows network interfaces in layer 2 / the nomenclature 



eth0



***ANS: UP***



**5. Which command is used to list and modify network interfaces on a Linux host?**



***ANS: ip link***





6\. **Which command is used to view the IP addresses assigned to network interfaces on a Linux host?**





***ANS: ip addr / ip a***





7\. **Which command is used to add a new entry to the kernel routing table?**



***ANS: ip route add***







8\. **What is the primary role of a router in a network?**



ANS: ***to connect two or more different networks together.***







9\. **What does a 0.0.0.0 entry in the Gateway field of a routing table mean?**



ANS: ***No gateway is needed to reach that destination.***







10\. **IP address changes made with ip addr add are lost after a system restart. Where must you save these settings to make them persistent?**



ANS: ***/ect/network/interfaces***







11\. **Which of the following best describes the limitation of a switch in networking?**



ANS: ***A switch can only deliver packets to hosts within the same network.***







12\. How many network interfaces (including loopback) are currently listed on caleston-lp10?



Run ip link to find out.



ip link: shows network interfaces in layer 2 / the nomenclature



ANS: ***2 interfaces***







13\. **Which keyword can be used in place of 0.0.0.0 when specifying a catch-all destination in a routing table entry?**



ANS: ***Default / 0.0.0.0. Both mean the same thing*** 





