###### Introduction ######
Bliss does not internally have a basic username/password authentication in place. This is normally not problematic when you are normally internally managing your library on your LAN. This, however, can become a problem if you want to expose bliss to the internet so that it can be managed remotely via the browser. 

Many web applications offload authentication or protection of this nature to an external web server which uses reverse-proxies to redirect HTTP requests to another application running on the web server. A notable one that is used for this application to serve static content more quickly as well is nginx. 

nginx supports basic HTTP authentication out of the box, you just have to use OpenSSH to create a username/password file for it to read from.

##### Windows #####

