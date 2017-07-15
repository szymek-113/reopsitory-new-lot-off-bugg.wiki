* IDE

Download Eclipse EE : http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/oxygenr
After installation in Eclipse go to Help -> Eclipse marketplace -> Search "Spring Tools" and add "Spring Tools 3.9.0 RELEASE"

* Server

Download Tomcat 9 - go to : http://www-eu.apache.org/dist/tomcat/tomcat-9/v9.0.0.M22/bin/ and download apache-tomcat-9.0.0.M22.exe   

In eclipse go to Servers window (Window -> Show View -> Servers) , add a new server, then double click on it, and at server properties window choose "Use Tomcat installation(takes control of Tomcat installation)" and click "set deploy path to the default value", then save changes

* Git bash

Download Git Bash : https://git-for-windows.github.io/ to be able to run git commands from console. 

* Import project to Eclipse

Go to File -> Import... -> Type and choose "Projects from git" -> Choose "Clone Url" -> Paste project Url and click next -> Select all branches and click next -> Choose location for project, and choose develop as an initial branch -> Choose "Import using new project wizard" and choose Maven project later. If a project wizard would not open (as in my case) then go to File -> Import... -> Existing Maven Project and choose project location on Your computer.

* Running a project 

If it's project first run, RMB on project -> Maven -> Update project. 

After that RMB on project -> Run as -> Run on server -> Choose Your Tomcat server and click finish

Go to browser and type http://localhost:8080/MeetingsScheduler/home or http://localhost:8080/home . You should see a welcome page.

* Developing

We will use "git flow" ( https://danielkummer.github.io/git-flow-cheatsheet/index.pl_PL.html )
Open git bash in project location
Type "git flow init" to initialize git flow

We will be using git flow features to develop new features to our application :)
