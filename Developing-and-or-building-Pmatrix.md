## Building The Project

## Prerequisites

The project should build and run on any java supported platform (Windows or Linux). Before proceeding please install the following tools in your environment:
```
a) Java. You need a Java JDK Java 1.6+ installed. OpenJDK works fine.
b) Maven (Maven 2 or 3) 
   http://maven.apache.org/
   Maven is a build system ( like Ant) which downloads necessary dependencies from remote repositories
c) Git (whichever version is latest for your distribution)
   http://git-scm.com/
   Git is a version control system
c) Eclipse IDE for Java EE Developers (Latest kepler version is OK)
    https://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr1
   Eclipse is the IDE which we prefer to use for OpennMS development
d) eclipse Git plugin (EGit)
    https://www.eclipse.org/egit/
    Eclipse EGit Feature
    Eclipse JGit Feature 
    Allows you to see changes to the git repo from within the Eclipse IDE
e) Eclipse Maven Integration (m2e) plugin
   https://eclipse.org/m2e/
   Allows native maven projects to be easily imported and built within Eclipse
f) Vaadin plugin for eclipse
   https://vaadin.com/eclipse
   Provides a visual editor for developing vaadin (gwt/ajax) components
g) Run Jetty Run plugin
   https://code.google.com/p/run-jetty-run/
   (Install jetty 7.x)
   Allows the project to be run in jetty withing Eclipse
```
## Checkout the project

This will create a directory called opennms-pmatrix which is the root git folder
cd opennms-pmatrix
git pull origin master (will pull the latest changes)

## Build the pmatrix project

The first time you build the project you need to compile the vaadin javascript. This takes quite a long time but only needs to be done once (unless you change the widget set - which we aren't doing) by enabling the compile-widgetset profile
```
cd opennms-pmatrix
mvn clean install -Pcompile-widgetset
```
(Note you will get some maven reported errors such as
[ERROR] INFO: Widgetsets found from classpath:
The vaadin documentation advises not to mind these "ERROR" labels as they are just an issue with the Vaadin Plugin for Maven. See https://vaadin.com/book/-/page/addons.maven.html  )

after the widgetset has been compiled, you can do shorter builds by just using
```
mvn clean install
```
This should start the build. Maven will download a number of dependencies before building the project. The build should complete with the words 'build successful'

## View the project in eclipse
```
(Note these steps require that eclipse has the m2e plugin installed)
a) start eclipse and select a new workspace location
b) right click in the Project Explorer and select import>Maven>Existing Maven Projects
c) browse to opennms-pmatrix as the Root Folder, select all the projects pom.xml and Finish
```
Eclipse should display dialogues saying importing maven projects and updating dependencies
When complete you will have five projects in your workspace;
```
opennms-pmatrix (the parent project)
opennms-pmatrix-tests (miscellaneous test classes which can be run manually)
vaadin-pmatrix (the osgi opennms-dashlet)
pmatrix-theme  (the osgi vaadin themes for the opennms-dashlet)
vaadin-pmatrix-war (the war project which is the main application if running in Jetty)
```
## Test the project

you can test the project in situ using the following commands
```
cd entimoss-misc/vaadin-pmatrix-war
in the vaadin-pmatrix-war project type
mvn jetty:run
open a browser and point to http://localhost:8080/vaadin-pmatrix/
```
Alternatively if you have the Run jetty run plugin installed you can run within eclipse
Set up correct configuration by right clicking on the vaadin-pmatrix project and selecting >run as> Run Configurations
```
Select jetty web app > vaadin-pmatrix
set jetty version to 7.n (latest version 7 will do) 
```
the project can now be run in the Eclipse IDE using  >run as>JettyRun

## deploy the project
Once you have built the project, each module will have a jar created in the target folder. See the instructions to [[deploy to a running OpenNMS|installing the Pmatrix application in OpenNMS]] or to a [[stand alone jetty web server|Deploying Pmatrix to Jetty]]. 