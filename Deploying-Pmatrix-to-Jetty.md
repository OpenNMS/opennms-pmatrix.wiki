## Introduction

Having successfully installed jetty following [[Setting up a Jetty Web Server for Pmatrix]], we now need to install the Pmatrix application.

## download and deploy Pmatrix war

The Pmatrix application is packaged as a war file named
```
    vaadin-pmatrix-war<version Number>.war
```
This can be built from source using the instructions [[Developing and or building Pmatrix]]

The war file is simply deployed by placing it in the directory
```
<jetty home>/webapps
```
The war can be hot deployed in a running server. However, before doing this, you should turn jetty off and set the following configuration files to make sure the application has its correct configuration

## persisted data directory TempHistory 

The pmatrix application regularly persists received data into files held in a local directory
you need to create a directory to store these files. Create this directory at the root of the Jetty installation
mkdir <jetty home>/TempHistory

h2. Jetty configuration files for pmatrix

To keep things simple, the configuration of the Pmatrix application is held in only a few files which are placed in the root directory of the jetty server i.e.;
```
<jetty home>/
      start.ini
      log4j2.xml
      pmatrix.properties
      pmatrixConfiguration.xml
```
h3. start.ini setting system variables for pmatrix

`<jetty home>/start.ini` is part of the standard Jetty distribution and is read whenever jetty starts. 
We create some java system variables in start.ini to bootstrap the pmatrix configuration. Part way down the start.ini file you will see a commented out JVM arguments section.
uncomment the --exec line and add the following lines;
```
 --exec
 # values added for pmatrix initialisation
 # standard way to set up jetty to use slf4j log and log4j2 
 -Dorg.eclipse.jetty.util.log.class=org.eclipse.jetty.util.log.Slf4jLog
 -Dlog4j.configurationFile=file:log4j2.xml

# tells pmatrix where to find its pmatrix.properties configuration file
 -Dpmatrix.properties.location=file:pmatrix.properties
```
## log4j2.xml setting logging levels for pmatrix

An example file is in the repository here https://github.com/OpenNMS/opennms-pmatrix/blob/master/vaadin-pmatrix/src/test/resources/log4j2.xml

create the following `<jetty home>/log4j2.xml` file. 
By default this will log through the Consol (stderr/stdout) to jetty's internal log which writes log files to the directory
```
<jetty home>/Logs 
Log files are rotated on each restart but an grow big if there are a lot of errors. Note that in production, you should change 
org.opennms.features.vaadin.pmatrix" level="debug"
to
org.opennms.features.vaadin.pmatrix" level="info"


<?xml version="1.0" encoding="UTF-8"?>
<configuration status="WARN">
  <appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n" />
    </Console>
  </appenders>
  <loggers>
    <Logger name="org.springframework" level="info" additivity="false">
      <AppenderRef ref="Console" />
    </Logger>
    <Logger name="org.opennms.features.vaadin.pmatrix" level="debug" additivity="false">
      <AppenderRef ref="Console" />
    </Logger>
    <root level="error">
      <appender-ref ref="Console" />
    </root>
  </loggers>
</configuration>

```

## pmatrix.properties sets main configuration properties for pmatrix

An example is in the repository here [example default pmatrix.properties](https://github.com/OpenNMS/opennms-pmatrix/blob/master/vaadin-pmatrix/src/main/resources/defaultpmatrix.properties) 

The pmatrix.properties file has the following contents. 

`pmatrix.config.performance.listener.port=8999`
Sets the port on which pmatrix listens for data. Port 8999 is the default port to which OpenNMS sends data
(this is set by org.opennms.rrd.tcp.port property in the rrd-configuration.properties file). You may need to change this if you have firewall issues

`pmatrix.config.filelocation`
sets the location and name of the primary configuration file for the tables to be displayed. The pmatrixConfiguration.xml is described TBD

The pmatrix display regularly holds most of its data in memory for fast calculations but persists this data regularly so that it can restart without loosing historical data. The data is persisted as an xml file within a given history directory. This is set outside the normal Jetty working directory so that it will not be overwritten on restart. If the server is restarted, the pmatrix application tries to read the persisted data before beginning it's operation. If the configuration used to create the persisted data is not compatible with the latest configuration, the data is dis-guarded.

`pmatrix.archive.directorylocation`
sets the directory location where persisted data will be saved. (Note that this should point to the directory TempHistory created above).

`pmatrix.archive.fileName`
gives the name for the file where historical data will be stored. The file is updated regularly and old versions of the file are given the filename appended with the date thus;
```
historyConfig.xml
historyConfig.xml.20143027033000
etc.
```

The maximum number of files which will be stored is given by the variable
`pmatrix.archive.fileMaxNumber`

if `pmatrix.archive.persistHistoricData=false`, no data is persisted; true, data is persisted

Finally, the regularity of persisting the data is set by a Cron definition given in the property
`pmatrix.archive.persistanceCron`

The definition of this cron string is quite complex but comprehensively described in 
http://www.quartz-scheduler.org/documentation/quartz-2.2.x/tutorials/crontrigger
In a production environment, persisting should not happen very often as it potentially interrupts data capture.
Perhaps an optimum setting is once an hour.

A full configuration is given below
```
 # ***********************************************************************************
 # This properties file sets the default pmatrix properties for loading configurations
 # ***********************************************************************************
 #
 # location of the XML configuration file which sets up the list of pmatrix displays
 # XML must conform to http://xmlns.opennms.org/xsd/config/pmatrix pmatrixConfig.xsd
 pmatrix.config.filelocation=file:pmatrixConfiguration.xml
 #
 # directory location where pmatrix application will  load/save the historical archive files of pmatrix calculation values
 pmatrix.archive.directorylocation=file:TempHistory
 #
 # name of the current archive file. (Note that the older archive files have a date appended to this name)
 pmatrix.archive.fileName=historyConfig.xml
 #
 # Maximum number of old archive files to keep before they are deleted
 pmatrix.archive.fileMaxNumber=3
 #
 # if false no data history will be used
 # if true historic date will be loaded on startup from pmatrix.archive.fileName and saved by running application
 # to pmatrix.archive.fileName. Each time a new <fileName>, is saved, the old file is renamed <fileName><Date>
 pmatrix.archive.persistHistoricData=true
 #
 # cron definition of when to save files
 # every 30 minutes= 0 0/30 * * * *
 # every 5  minutes= 0 0/5 * * * *
 # see http://www.quartz-scheduler.org/documentation/quartz-2.2.x/tutorials/crontrigger
 # see also http://www.cronmaker.com/ for on line utility to help
 pmatrix.archive.persistanceCron=0 0/5 * * * ?
```

## Examining JMX instrumentation with jconsole

(NOTE JMX only works within Jetty stand alone and not in the OpenNMS karaf OSGi container which would probably need to have apache aries installed to work)

The pmatrix application has been instrumented with JMX beans. The mvn:jetty-run target already has the correct configuration to run JMX. In a production environment, to be able to see these beans you need to set up jetty to allow JMX monitoring. To do this uncomment the following line in start.ini
```
etc/jetty-jmx.xml
```
for more details see https://wiki.eclipse.org/Jetty/Howto/Run_Jetty_with_JConsole

The jconsole JMX monitor is a standard feature in the Java JDK. Start jconsole by typing 'jconsole' in a new terminal. (Don't close the terminal as it will close jconsole)

When Jconsole starts, select connection>new connection
If using mvn:jetty-run connect to org.codehaus.plexus.classworlds.launcher.Launcher jetty:run
If using a stand alone Jetty, connect to the application which has 'org.eclipse.jetty.xml.XmlConfiguration' in its name 

select 'insecure' connection (we haven't enabled SSL security or login for JMX)

select the mbeans tab
at the bottom of the list of beans you will find mbeans beneath the classpath
org.opennms.features.vaadin.pmatrix.engine

PmatrixPerfDataListenerBuffered class exposes the following attributes

Performance Messages are the actual values processed for display
These values are used for the display if the 'filepath' matches the pmatrix spec.
 numberPerfMessagesProcessedByMatrix: Count of performance messages received and used for display
 numberPerfMessagesReceived: Count of performance messages received

Message buffers are the containers of performance data sent from OpenNMS. 
(They may contain several performance measures)
 numberMessageBuffersProcessed: Count of message buffers processed by PmatrixPerfDataQueueListenerThread
 numberMessageBuffersReceived: Count of message buffers processed by PmatrixPerfDataQueueListenerThread
(you can also use a reset counters Operation to zero these counters)

DataPointMapDaoImpl class exposes the following attributes
  dataPointMapUpdateListenersCount: The count of instances of pmatrix displays registered for updates. (This corresponds to the number of displays simultaneously open for viewing in a browser).

## Configuring the pmatrix tables

The next step is to create the file described by pmatrix.config.filelocation (here pmatrixConfiguration.xml) to configure your tables. This is covered in [[Configuring Pmatrix Tables]]