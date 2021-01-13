### What is nimi-bot

A collection of Virtual Machines behind the National Instruments firewall that monitor the `nimi-python` repository for PRs and automatically run all the system tests on supported environments.

These VMs consist of a Jenkins-based coordinator and several agents. The agents have all the driver runtimes installed and execute the tests for a single driver in a single environment (example: `system-tests/win64/nifgen`).

Because `nimi-bot` sits inside NI's firewall, external contributors cannot see the logs. An admin with access to NI's network needs to copy failing logs manually to the PR ([#1196](https://github.com/ni/nimi-python/issues/1196)).

### Commands to system test runner
You can give commands to the system test runner via comments on the pull request.

* The GitHub Pull Request Builder plugin by default does not build all pull requests. Instead, it will build any pull request by an admin or by anyone added to the whitelist.
  * If someone creates a PR and the build not automatically started, GHPRB will post a comment from nimi-bot with the question 'Can one of the admins verify this patch?'
  * The following commands are available to admins:
    * 'ok to test' - will test additional commits to this PR
      * Used as a response to 'Can one of the admins verify this patch?' when you don't want to add this user to the whitelist but don't want to have to okay each commit
    * 'test this please' - run a test without a corresponding commit
      * Can also be used as a response to 'Can one of the admins verify this patch?' if you only want to test once
    * 'add to whitelist' - add user to whitelist
      * Any additional PRs by this user will automatically start a test
    * 'skip' - don't automatically build this PR
* I have added 'ni' to the whitelist so anyone in the NI GitHub organization should automatically have their PRs tested

### Configuration
1. Install Windows
1. Install Drivers (using last released DDVD)
1. Install Chrome
1. Update everything
1. Shutdown & take snapshot (if using a Virtual Machine)
1. Install Python 2.7 and 3.6, 32 bit and 64 bit
    * Install locations should be `c:\python27`, `c:\python27-32`, `c:\python36`, and `c:\python36-32` as appropriate
    * Copy c:\python36\python.exe to c:\python36\python3.exe
1. `pip install tox tox-globinterpreter`
1. `tox --scan c:/python*/python.exe c:/python3*/python3.exe`
    * This is to allow selecting 32 bit in tox
1. Install mingw from https://sourceforge.net/projects/mingw/files/latest/download
1. Using installation manager, install mingw-developer-tools
1. Add "C:\MinGW\msys\1.0\bin" to path
1. Create simulated devices in MAX
1. Command: `tox -e clean,codegen && tox -e system_tests`
1. Snapshot (if using virtual machine)
1. Disable NI web server
    1. Goto localhost:3582
    1. May need to install Silverlight
    1. Move webserver to different port, or disable altogether
1. Install Jenkins LTS
1. Configure according to requirements
1. Install "GitHub pull request builder plugin"
1. Configure according to https://github.com/jenkinsci/ghprb-plugin
1. Create job with GitHub pull request as the trigger