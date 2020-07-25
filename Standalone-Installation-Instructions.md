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

# 1. Ubuntu packages
On your terminal enter the following command to install all the Linux packages needed for this project: <br />
`sudo apt install libsnmp-dev snmp-mibs-downloader gcc python3-dev python3-venv nginx git`

# 2. GitHub Clone
Clone the repository using the command: `git clone https://github.com/rluzuriaga/Open-Printer-Management-System.git` and then change directory into it using `cd Open-Printer-Management-System` <br />
I recommend cloning the repository your home directory, that means the path to the project would be `/home/username/Open-Printer-Management-System`

# 3. Make Python virtual environment (optional but recommended)
To create a Python virtual environment use the command: `python3 -m venv venv`.<br />
To activate the virtual environment use the command: `source venv/bin/activate`

# 4. Install needed Python libraries
Use the command `pip install -r requirements.txt`. This will install Django, gunicorn, and easysnmp. <br />
You might get some errors in red
```
...
error: invalid command 'bdist_wheel'
-----------------------------------------
ERROR: Failed building wheel for easysnmp
...
```
If the above error above is **not** at the very end of the command output, then easysnmp **should** have been installed. To test if everything got installed correctly, use this command: `pip freeze. You should see these packages installed
```
...
Django==...
easysnmp==...
gunicorn==...
...
```
If you do, everything is installed correctly! If you don't, please [create an issue.](https://github.com/rluzuriaga/Open-Printer-Management-System/issues)

# 5. Project configuration
In this section, you will configure how often the system is going to update the toner data in the background as well as set up the database for the system.<br />

The system is setup to update the toner data every 10 minutes and to use a file based Database called SQLite. If you want to just use the default then you can skip to #6.

### Change how often the toner is updated
To do this you will need to edit the settings.py file in the project. Using the same Terminal window from the previous steps, change directory into the inner `Open-Printer-Management-System` folders