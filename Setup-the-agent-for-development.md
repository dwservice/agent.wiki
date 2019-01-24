This document explain all steps in order to set up IDE and start the agent for development.

#### Install python2.7
###### Linux
Usually in Linux it is already present or you can download it from the software repository. In alternative you can compile it by [source](https://www.python.org/downloads/).

###### Windows an Mac
Download from [python](https://www.python.org/downloads/) website the last version of python2.7. Follow step of installer. 


#### Install g++/make
###### Linux
You can download it from software repository. The command to execute can change by linux distro:

```
Debian: apt-get -y install build-essential
Centos: yum groupinstall 'Development Tools'
```

###### Mac
<<<<<<< HEAD
If g++/make are not If g++/make are not already present, install xcode.present, install xcode.
=======
If g++/make are not If g++/make are not already present, install xcode.
>>>>>>> branch 'master' of https://github.com/dwservice/agent.wiki.git

###### Window
- Download [Mingw-w64](https://mingw-w64.org) version [64bit](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-win32/sjlj/) or [32bit](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/8.1.0/threads-win32/sjlj/).
- Extract file on your filesystem (e.g. C:\mingw64).
- Adding C:\mingw64\bin on PATH Environment Variable in Windows.  

#### Install Eclipse
- Download and install Java [jdk11](https://www.oracle.com/technetwork/java/javase/downloads/index.html).
- Download and install from [Eclipse](https://www.eclipse.org/downloads/packages/) web site the Eclipse IDE 2018/12 for Enterprise Java Developers.
- Open Eclipse and create a new workspace (e.g. c:\dwservice).

![Eclipse Create Workspace](images/eclipse-create-workspace.png)

- Open Eclipse Marketplace.

![Eclipse Open Marketplace](images/eclipse-open-marketplace.png)

- Install PyDev package.

![Eclipse Install PyDev](images/eclipse-install-pydev.png)

- Install CDT package.

![Eclipse Install CDT](images/eclipse-install-cdt.png)

- Open prospective PyDev, C/C++ and Git.

![Eclipse Open Prospective](images/eclipse-open-prospective.png)

- Configure Python interpreter.

![Eclipse Open Prospective](images/eclipse-python-config1.png)

- Choose python execute from installation path of python2.7, then click "Apply and Close".

![Eclipse Open Prospective](images/eclipse-python-config2.png)

#### Set up the sources

- From Git prospective click "Clone a Git Repository". 

![Eclipse Git Prospective](images/eclipse-git-prospective.png)

- Set https://github.com/dwservice/agent.git in URI and your GitHub authentication 

![Eclipse Git Clone 1](images/eclipse-git-clone1.png)

- On last step set destination directory, then click "Finish".

![Eclipse Git Clone 2](images/eclipse-git-clone2.png)

- Import projects from agent repository.

![Eclipse Git Import 1](images/eclipse-git-importprojects1.png)

- Select all eclipse project (unselect first item "agent") then click "Finish".

![Eclipse Git Import 2](images/eclipse-git-importprojects2.png)


#### Set up the Agent 

In order to set up the agent you need to create an agent from your [DWService](https://www.dwservice.net) account to getting installation code. Then you can proceed with the following steps: 

- Select PyDev prospective.

![Eclipse Git Import 2](images/eclipse-pydev-prospective.png)

- Compile all c++ libraries. Run script "compile_all.py" from "make" project.

![Eclipse PyDev Compile All 1](images/eclipse-pydev-compileall1.png)

- If compilation was complete correctly, you will see in the console something like:

![Eclipse PyDev Compile All 2](images/eclipse-pydev-compileall2.png)

- Create config.json. Run script "create_config.py" from "make" project.

![Eclipse PyDev Create Config 1](images/eclipse-pydev-createconfig1.png)

- If config.json was generated, you will see the file in "core" project.

![Eclipse PyDev Create Config 2](images/eclipse-pydev-createconfig2.png)

- Now you are ready to start the agent. Run script "agent.py" from "core" project.

![Eclipse PyDev Run Agent 1](images/eclipse-pydev-runagent1.png)

- If agent is connected to DWService, you will see in the console something like:

![Eclipse PyDev Run Agent 2](images/eclipse-pydev-runagent2.png)


Congratulation, you are ready to develop DWService agent.
