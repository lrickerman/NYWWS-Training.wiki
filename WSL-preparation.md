## This tutorial is based on a Windows Subsystem for Linux (WSL). Examples and demonstration will be shown in Ubuntu. If you do not have a similar subsystem or terminal, or do not know what this means, please see Manual_guide.pdf. Please note that WSL is required for this method of transfer. The other option is manual retrieval from the webpage.

### This requires use of an SSH key. If you do not have one, you can generate one by doing the following in a terminal:

`ssh-keygen -t rsa`

You will encounter the following prompts:

> `Enter file in which to save the key (/home/[USER]/.ssh/id_rsa):`

> `Enter passphrase (empty for no passphrase):`

> `Enter same passphrase again:`

> `Your identification has been saved in (**/path/to/id_rsa**).`

> `Your public key has been saved in (_**/path/to/id_rsa.pub**_).`

> `The key fingerprint is: …`

> `The key's randomart image is: …`

Make note of the path where the keys are saved and the names of the keys (public and private).

Navigate to /path/to/id_rsa.pub (public key, italicized above).

`cat id_rsa.pub`

Copy the full SSH key beginning with ‘ssh-rsa’ and ending with your ‘[USER@]HOST’

Ping the IP of the instrument to ensure connection. Example:

`ping 10.49.62.193`

Add your SSH key to the instrument (covered in Ubuntu installation).

From the online dashboard after logging into the instrument, click on the little person icon in the top left and navigate to ‘My Profile’.  Click ‘+ Add SSH Key’, enter in your name and the copied ssh.pub, and click ‘Save’.

