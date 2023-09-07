# Introduction
* Local file inclusion vulnerabilities allow the attacker to specify a file on the target machine to be displayed or run. For instance, a poorly constructed web application could allow the attacker to display the underlying source code of a page or an arbitrary file like /etc/passwd.  If the vulnerability allows the attacker to specify a remote source for inclusion, this allows things like a remote web shell to be included.
* For the sake of this lab we are going to be running a PHP web server as our target machine. This machine was run locally.


## File Output
* In order to output the contents of a file you need to have an accurate URL that accesses a PHP file.
* Once you have this URL you can input the path of a file after the equal sign next to the .PHP and this will output the contents of said file.
* An example of this can be seen in the image below:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/6472313d-016b-427a-889e-b92cfde417ef)
* You cannot run commands by inputting them in the same spot. You can only refer to files. However, you can still run commands via a PHP file.


## Python Web Server with PHP -S
* A more advanced approach to this attack requires you to host your own Python web server.
* Hosting this Python web server allows you to refer to local files on your machine.
* This in turn allows you to create your own files like PHP files where you can run Linux commands.
* When you get your HTTP server up you can add it after the index.php=
* For example: HTTP://127.0.0.1/index.php?page=http://127.0.0.1:8000/rfi.php
* An example PHP file can be seen below that will run the PWD command which outputs the current directory:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/5da77ad4-15c0-45f6-9901-8d36e8599b4c)
* The image below shows the output of this command when browsing to it:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/bbdbdcd1-2cfe-4744-8ee9-f20860cce921)
