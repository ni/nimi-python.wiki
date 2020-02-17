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
1. Create four independent clones - "Win 32bit Agent N" and "Win 64bit Agent N"
1. Install Java on agents
1. Edit "Jenkins Server" to have 4GB
1. Start all VMs
1. Rename all computers to have reasonable names (nimibot-jenkins, nimibot-win-32-1, nimibot-win-64-1)
1. On agent machines, add another 60 GB driver, map to c:\JenkinsAgent
1. [Download and install Jenkins LTS](https://jenkins.io/download)
1. Let Jenkins install default plugins
1. Install additional plugins:
    1. Build timeout
    1. GitHub Integration Plugin
    1. GitHub Pull Request Builder
    1. Job DSL
    1. Nested View Plugin
    1. Parameterized Trigger plugin
    1. OWASP Markup Formatter Plugin
    1. Pipeline
    1. Pipeline: GitHub
    1. Pipeline: GitHub Groovy Libraries
    1. SSH Build Agents plugin
    1. Timestamper
    1. xUnit plugin
    1. Throttle concurrent builds
1. Reboot Jenkins server
1. Add credential for computer login (administrator/****?)
1. Add node for each agent
    1. node name same as computer name
    1. 2 Executor, Remote Root name: c:\JenkinsAgent
    1. Launch Method: Launch agent via SSH, host name is computer name, credentials is what you added above, host key verification is none
    1. Label is win32, win64 or linux64
1. Install appropriate Python to each agent
1. Install driver runtimes to each agent
1. Create persistent NI-Scope devices:
    1. NI PXI-5142 - name "5142"
    1. NI PXI-5124 - name "5124"
1. Create seed job
    1. Description "Seed job to generate all system test jobs"
    1. Source Code Management: None
    1. Add build step: Process Job DSL
    1. Select "Use the provided DSL script"
    1. Copy and paste `system_test_jobs.groovy` from Tools dir in repo into script text box
    1. Save
1. Run seed job


