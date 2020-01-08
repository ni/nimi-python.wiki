Steps to set up new server with multiple agents. One agent will run 32 bit Python's and the other will run 64 bit Python's. Eventually, a Linux agent can be added.

These steps assume using VMWare Workstation.

1. Create VM - "Jenkins Server"
    1. 2GB
    1. 1 Processor with 2 threads
    1. 60 GB HDD
    1. Everything else default
1. Install Windows 10 64 bit - 1909 at the time of this writing
1. Check for updates to make sure completely up to date
1. Install Browser other than Edge or IE
1. [Install git](git-scm.com/downloads)
1. [Enable SSH Server/Developer mode](https://www.ctrl.blog/entry/how-to-win10-ssh-service.html)
1. Reboot - to finish enabling SSH
1. Shutdown
1. Create two independent clones - "Win 32bit Agent" and "Win 64bit Agent"
1. Install Java 8 on agents
1. Edit "Jenkins Server" to have 4GB
1. Start all VMs
1. Rename all computers to have reasonable names (nimibot-jenkins, nimibot-win-32-1, nimibot-win-64-1)
1. [Download and install Jenkins LTS](https://jenkins.io/download)
1. Let Jenkins install default plugins
1. Reboot Jenkins server
1. Add credential for computer login (administrator/****?)
1. Add node for each agent
    1. node name same as computer nane
    1. 1 Executor, Remote Root name: c:\Jenkins
    1. Launch Method: Launch agent via SSH, host name is computer name, credentials is what you added above, host key verification is none
    1. Label is win32, win64 or linux64
1. Install appropriate Python to each agent
1. Install driver runtimes to each agent
1. Create build jobs


