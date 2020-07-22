# !This wiki page is not finished!

# Preface
This system has been written and tested using Ubuntu 18.04. I'm pretty sure that it would work on Ubuntu 19.04 & 20.04 and will be testing those versions in the future. If you want to install this system on your computer just to test how it work, I am working on another wiki page just for that (will update this page with the link).

I am also working on making this into a Docker container image so that the installation process is a lot easier.

***

In this wiki page, I will be walking you through installing this program on your Ubuntu server and setting it up with Nginx to host the site on your network.

# Requirements
* Ubuntu 18.04 (Desktop version is fine or you can use the Server version if you know what you are doing)
* Python3.6 or newer (is included in Ubuntu but just putting it here just in case)
* sudo user account (can be done with the root user but for security reasons I don't recommend it)

The rest I will walk you through installing.

# 0. Ubuntu packages
On your terminal enter the following command to install all the packages needed for this project:

`sudo apt install libsnmp-dev snmp-mibs-downloader gcc python3-dev python3-venv nginx`