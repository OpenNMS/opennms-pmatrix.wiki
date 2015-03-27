## Introduction
(Please note the dashlet deployment can only be done with OpenNMS version 1.13.x onwards)

The Pmatrix application is available as an osgi module which can self register with the opennms dashboard application (OpenNMS 1.13.x onwards). The application is designed to be deployed directly into the OpenNMS OSGi container deploy directory where it will register its services as a dashlet available for for configuration in the OpenNMS dashboard configuration UI. 
## Installation
Pmatrix is installed  in OpenNMS by dropping 2 files into the `<opennms-home>\deploy` directory
```
<opennms-home>\deploy\pmatrix-theme-<version number>.jar
<opennms-home>\deploy\vaadin-pmatrix-<version number>.jar
```
This can be done on a running OpenNMS instance and there is no need to restart OpenNMS. However the Pmatrix configuration in \etc will only be read once either on startup or when the jars are deployed. You can remove and then replace the jars to force a restart of the Pmatrix application and re-read of the configuration.

## Configuration
Pmatrix is configured in OpenNMS by dropping 2 files into the `<opennms-home>\etc` directory
```
<opennms-home>\etc\pmatrix.properties
<opennms-home>\etc\pmatrixConfiguration.xml
```
If these files are not present, Pmatrix will start but with a default dummy configuration. The content of these files is described in  [[Configuring Pmatrix Tables]]

## Enable the TCP Exporter

In order to actually get data to the dashlet, the TCP exporter has to be enabled. 

Edit the <code>rrd-configuration.properties</code> file and configure it by filling in the appropriate values:

     # If you would like to export performance data to an external system
     # over a TCP port, please set org.opennms.rrd.usetcp to 'true' and fill
     # in your values for the external listener.
     #org.opennms.rrd.usetcp=false
     org.opennms.rrd.usetcp=true
     #
     # The IPv4 address or hostname of the target system
     #org.opennms.rrd.tcp.host=
     org.opennms.rrd.tcp.host=localhost
     #
     # The TCP port where the target system is listening for performance data
     #org.opennms.rrd.tcp.port=
     org.opennms.rrd.tcp.port=8999
     #
     # The queue size for outgoing TCP metrics
     #org.opennms.rrd.queuing.queueSize=50000

The listen port of 8999 is configured in the Pmatrix properties file.