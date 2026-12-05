T1:

Which port number does the SSH service use by default?



**ANS: 22**



T2:

If you run ssh devapp01 in the terminal, which user are you using to connect to the server?



**ssh devapp01**



**the user is displayed at the beginning of the directory position in the terminal.**



T3:

Now, let's set up password-less ssh between Bob's laptop and the Dev Application server devapp01.



We will make use of bob's user account that has been created in the application server.



First, generate the SSH key-pair using the ssh-keygen command in the caleston-lp10 server.



Key Type - RSA





**ssh-keygen -t rsa**



then enter through password selection.



success



T4:

The public key created using the previous command is:



When generating the ssh key, it will tell you in the text output which directory the public key has been saved in.



in this case it is **/home/bob/.ssh/id\_rsa.pub**





T5:

Copy the public key to the target server devapp01.





Make use of the ssh-copy-id command





**ssh-copy-id bob@devapp01**





T6:

Which file on the target server is the public key copied in to?





**/home/bob/.ssh/authorized\_keys**





T7:

Finally, copy the file /home/bob/caleston-code.tar.gz from Bob's laptop to the server devapp01





Copy the file to Bob's home directory.





utilize the scp command like before.



SCP: secure copy protocol.





**scp /home/bob/caleston-code.tar.gz devapp01:/home/bob**







What was the purpose of copying the file to the devapp01 server?



proving the passwordless SSH setup works and simulating a real-world code deployment.

