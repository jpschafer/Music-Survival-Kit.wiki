# Introduction #
Bliss does not internally have a basic username/password authentication in place. This is normally not problematic when you are normally internally managing your library on your LAN. This, however, can become a problem if you want to expose bliss to the internet so that it can be managed remotely via the browser. 

Many web applications offload authentication or protection of this nature to an external web server which uses reverse-proxies to redirect HTTP requests to another application running on the web server. A notable one that is used for this application to serve static content more quickly as well is nginx. 

nginx supports basic HTTP authentication out of the box, you just have to use OpenSSH to create a username/password file for it to read from.

## Windows ##

nginx.org has readily available Windows binaries for you to use. you can retrieve them here: http://nginx.org/en/download.html. 

As of the writing of this tutorial, I used 1.10.3 which is the current stable version: http://nginx.org/download/nginx-1.10.3.zip.

*This tutorial does not describe how to run nginx as a service of that nature, useful tools to handle this would be Firedaemon Pro or to search online for batch scripts which will setup nginx as a service for you. I may add information on this at a later date*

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



