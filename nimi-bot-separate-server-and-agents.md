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
1. Shutdown
1. Create two independent clones - "Win 32bit Agent" and "Win 64bit Agent"
1. Edit "Jenkins Server" to have 4GB
1. Start all VMs
    1. Download and install Jenkins LTS
    1. https://jenkins.io/download
    1. Let Jenkins install default plugins
    1. 
