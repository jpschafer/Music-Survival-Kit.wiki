# Introduction #
Bliss does not internally have a basic username/password authentication in place. This is normally not problematic when you are normally internally managing your library on your LAN. This, however, can become a problem if you want to expose bliss to the internet so that it can be managed remotely via the browser. 

Many web applications offload authentication or protection of this nature to an external web server which uses reverse-proxies to redirect HTTP requests to another application running on the web server. A notable one that is used for this application to serve static content more quickly as well is nginx. 

nginx supports basic HTTP authentication out of the box, you just have to use OpenSSH to create a username/password file for it to read from.

## Windows ##

nginx.org has readily available Windows binaries for you to use. you can retrieve them here: http://nginx.org/en/download.html. 

As of the writing of this tutorial, I used 1.10.3 which is the current stable version: http://nginx.org/download/nginx-1.10.3.zip.

*This tutorial does not describe how to run nginx as a service of that nature, useful tools to handle this would be Firedaemon Pro or to search online for batch scripts which will setup nginx as a service for you. I may add information on this at a later date*

### Setup nginx ###
1. extract nginx-1.10.3 to C:/nginx-1.10.3 or another directory of your choosing, it is not an installer so it really doesn't matter, I personally have it loaded on a secondary drive under a folder I called "servers".

2. go to the conf subfolder and open up nginx.conf in notepad and replace the server configuration with the following.

```
	server {
		listen 80;
		server_name localhost;
		auth_basic "Please Type User/Pass";
		auth_basic_user_file passwords;
  
		location / {
			proxy_pass http://localhost:3220;
			proxy_redirect off;
		}
	}
```

### Create and copy Password ###
1. If you do not already have cygwin, download and install from here: https://cygwin.com/install.html

2. Inside of Cygwin run the following command, replacing the username to your choice. Cygwin will then ask you for a password to type, and will read it in a Unix-like fashion. If you're unfamiliar with unix/linux this means that as you type your password the "Password:" field will remain blank so no one can even determine the number of characters of your password.

```
printf "yourusername:$(openssl passwd -apr1)" > passwords
```

Once finished hit enter. OpenSSH will print the encrypted password, which is hashed with the Apache apr1 hashing format, to a file called passwords. 

5. To find this file in Windows explorer, go to:
#### 64-bit ####
C:\cygwin64\home\<Windows_Username>
#### 32-bit ####
C:\cygwin\home\<Windows_Username> 

6. Copy the passwords file to the root of your nginx installation (same folder as nginx.exe). 

### Run nginx ###
7. nginx now has all of the information it needs to run basic HTTP authentication. Run cmd.exe and cd to the directory of nginx. simply run nginx.exe and your server should successfully initialize and be ready to receive requests. If you are having problems with nginx being unable to attach itself to port 80, either try a different port, or make sure you do not have any other applications which may be already using the port (Skype likes to use it and you'll need to disable that under advanced settings).

8. Type 127.0.0.1 in your browser to access bliss behind nginx. nginx should have a browser pop-up asking for your username and password you created earlier, fill those fields and bliss should successfully get served.

Thank you to Dan for first pushing me in the right direction to setup this myself, as well as being very helpful at support for his own application. This is my first Public Wiki-based tutorial, so please to do not tear me apart for it being disorganized or hard to follow, I will continue to update the format and formalize it more as I learn better Wiki writing practices.



