h1. Building The Project

h2. Prerequisites

The project should build and run on any java supported platform (Windows or Linux). Before proceeding please install the following tools in your environment:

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

h2. Checkout the project

clone the repository using 
git clone ssh://xp-dev.com/entimoss-misc
or 
git clone ssh://user@xp-dev.com/entimoss-misc
(where user is your xp-dev.com username)
Read the xp-dev.com instructions for authentication using certificates and other information on checking out projects

This will create a directory called entimoss-misc which is the root git folder
cd entimoss-misc
git pull origin master (will pull the latest changes)

entimoss-misc contains a folder opennms-pmatrix. This is the pmatrix project

h2. Build the pmatrix project

The first time you build the project you need to compile the vaadin javascript. This takes quite a long time but only needs to be done once (unless you change the widget set - which we aren't doing) by enabling the compile-widgetset profile

cd opennms-pmatrix
mvn clean install -Pcompile-widgetset

(Note you will get some maven reported errors such as
[ERROR] INFO: Widgetsets found from classpath:
The vaadin documentation advises not to mind these "ERROR" labels as they are just an issue with the Vaadin Plugin for Maven. See https://vaadin.com/book/-/page/addons.maven.html  )

after the widgetset has been compiled, you can do shorter builds by just using
mvn clean install

This should start the build. Maven will download a number of dependencies before building the project. The build should complete with the words 'build successful'

h2. View the project in eclipse

(Note these steps require that eclipse has the m2e plugin installed)
start eclipse and select a new workspace location
right click in the Project Explorer and select import>Maven>Existing Maven Projects
browse to opennms-pmatrix as the Root Folder
select all the projects pom.xml and Finish
Eclipse should display dialogues saying importing maven projects and updating dependencies
When complete you will have three projects in your workspace;
opennms-pmatrix (the parent project)
opennms-pmatrix-tests (miscellaneous test projects)
vaadin-pmatrix (the war project which is the main application)

h2. Test the project

you can test the project in situ using the following commands
cd entimoss-misc/vaadin-pmatrix
in the vaadin-pmatrix project type
mvn jetty:run
open a browser and point to http://localhost:8080/vaadin-pmatrix/

Alternatively if you have the Run jetty run plugin installed you can run within eclipse
Set up correct configuration by right clicking on the vaadin-pmatrix project and selecting >run as> Run Configurations

Select jetty web app > vaadin-pmatrix
set jetty version to 7.n (latest version 7 will do) 

the project can now be run in the Eclipse IDE using  >run as>JettyRun