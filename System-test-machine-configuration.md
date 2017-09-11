1. Install Windows
1. Install Drivers (using last released DDVD)
1. Install Chrome
1. Update everything
1. Shutdown & take snapshot (if using a Virtual Machine)
1. Install Python 3.6
      1. Add to path
      1. Customize
      1. Install for all users
      1. Set install path to Python36
1. 'pip install tox'
1. Install mingw from https://sourceforge.net/projects/mingw/files/latest/download
1. Using installation manager, install mingw-developer-tools
1. Add "C:\MinGW\msys\1.0\bin" to path
1. Create simulated devices in MAX
1. Command: "tox -e clean,codegen PYTHON_CMD=python && tox -e system_tests"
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