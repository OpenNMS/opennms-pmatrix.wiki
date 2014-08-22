## Introduction

The Pmatrix application has currently been written to be deployable as a Java war file in a JEE environment. In theory the application should run in any JEE web server such as Tomcat, Jboss etc. However it has been built and test using the Eclipse Jetty Web server and javax.servlet container (http://www.eclipse.org/jetty/). jetty is the web server using within OpenNMS and this means that in future the Pmatrix application can be developed into a fully integrated OpenNMS feature.

The following instructions describe how to deploy the Pmatrix application stand alone within a Jetty server. Other applications could share the same server but this configuration is for a single instance of the Pmatrix application. This describes a basic configuration and a offers a starting point for more advanced configurations. Jetty provides out of the box features offering SSL (https) and user access authentication. To understand how to configure these features please consult the Jetty documentation.
Once you have set up Jetty you can proceed to [Deploying Pmatrix to Jetty]

## Installing Jetty

Jetty can be installed in Windows and Linux environments. Once Jetty is installed, the configuration and deployment of Pmatrix is identical in all cases (although the absolute location of the configuration files may change).

## Prerequisites

You need to ensure that a Java JDK version 1.6 or higher (not just the JRE) is installed on your machine and included in the classpath. To check this is done correctly open a terminal and type 
   java -version
you should see a response like
   java version "1.7.0_45"

and then
javac -version
you should see a response like
   javac 1.7.0_45

In both cases you should see the version of the java installation printed.

## Jetty Linux RPM installations

RPM package installations are available for Centos/Redhat distributions and are described at 
http://wiki.eclipse.org/Jetty/Starting/Downloads#Linux_Distributions
The package manager should set up a basic Jetty service configuration

## Installing Jetty to a local directory

If you choose instead to download and unpack a jetty distribution to a local directory, you an download a jetty zip from http://download.eclipse.org/jetty/stable-7/dist/ and simply unpack the zip/gz file into a local directory. Jetty can be run from this location. 
 You will need to ensure that the JETTY_HOME environment variable is set to the location of the Jetty directory before running <jetty home>/bin/jetty.sh. The easiest way to do this is to modify jetty.sh and add the following lines below the initial comment block

`
JETTY_HOME=../
export  $JETTY_HOME
`

## Testing Jetty

If you have installed jetty stand alone, type
cd <jetty home>/bin
sh ./jetty.sh start
you should see something like
Starting Jetty:...
... OK

by default jetty will be running on port 8080
browse to http://localhost:8080/
you should see a Jetty splash screen from the default test application

to stop jetty type 
sh ./jetty.sh stop

## Removing example applications

Jetty comes supplied with several sample applications already deployed. Although Pmatrix will work along side these, they should be removed for a production system. To remove the applications do the following;
```
remove <jetty home>/webapps/spdy.war
remove <jetty home>/webapps/test.war
remove <jetty home>/webapps/test.d directory and its contents
remove <jetty home>/context/test.xml
remove <jetty home>/context/javadoc.xml
```
## Adding a moved context

You can force jetty to redirect unknown urls to the pmatrix page by creating the following file and placing it in the directory
```
<jetty home>/context
move-context-pmatrix.xml 

<?xml version="1.0"  encoding="ISO-8859-1"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure.dtd">

<Configure class="org.eclipse.jetty.server.handler.MovedContextHandler">
  <Set name="contextPath">/</Set>
  <Set name="newContextURL">/vaadin-pmatrix</Set>
  <Set name="permanent">false</Set>
  <Set name="discardPathInfo">true</Set>
  <Set name="discardQuery">false</Set>
  <Set name="expires">-1</Set>
</Configure>
```

## Next Steps

Once you have set up Jetty you can proceed to [Deploying Pmatrix to Jetty]