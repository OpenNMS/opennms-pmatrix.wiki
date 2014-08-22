## Introduction

In this section we shall describe how to set up OpenNMS to send performance data to Pmatrix and how to set up Pmatrix to correctly display this data.

## Configuring OpenNMS to send data

### setting up OpenNMS performance data forwarding

The OpenNMS instructions for setting up performance data forwarding are here:
see http://www.opennms.org/wiki/Performance_Data_TCP_Export
This page also links to an OpenNMS test jar (perfdata-receiver-1.0.jar) which can be used to test that OpenNMS is sending data.

### Testing utilities 

In addition to the OpenNMS performance receiver, there are two test utilities for pmatrix. These are contained in the jar file: opennms-pmatrix-tests-<version>-jar-with-dependencies.jar 

This jar contains tests to collect TCP performance data from OpenNMS into an xml file
or to send performance data from an xml file as if it came from OpenNMS
Help is available if you simply type
`java -jar opennms-pmatrix-tests-<version no>-jar-with-dependencies.jar` 

### Performance Receiver to pre-record data

To collect data use the following java command on this jar file:
```
java -cp opennms-pmatrix-tests-<version>-jar-with-dependencies.jar org.opennms.features.vaadin.pmatrix.test.PerfTestDataCollector  8999 ./newtestfile.xml
```
(where 8999 can be any port number and ./newtestfile.xml can be any relative or absolute file path/name)
(Note if the file already exists its name will be appended with a date and the file preserved before a new file is written)

### Sender to send pre-recorded data

To send data previously stored in a file use the following java command on this jar file:
```
java -cp opennms-pmatrix-tests-<version>-jar-with-dependencies.jar org.opennms.features.vaadin.pmatrix.test.PerfTestDataSender localhost 8999 ./testfile.xml
```
(where localhost can be replaced with a dns name or IP address, 8999 can be any port number and ./testfile.xml can be any relative or absolute file name)

# Configuring Pmatrix to received data

The [example default configuration file PmatrixConfiguration.xml](https://github.com/OpenNMS/opennms-pmatrix/blob/master/vaadin-pmatrix/src/main/resources/defaultPmatrixConfiguration.xml) contains a working configuration with comments to get you started. 

The [example default pmatrix.properties](https://github.com/OpenNMS/opennms-pmatrix/blob/master/vaadin-pmatrix/src/main/resources/defaultpmatrix.properties) also contains a starting point.


