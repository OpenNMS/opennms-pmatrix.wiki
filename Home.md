##  Introduction

<a href="http://tmxatrium.com">TMX Atrium</a> is using OpenNMS to collect on a number of latency metrics. Since providing low-latency networks is their business, they wanted a way to visualize this data in real time, thus they sponsored the development of this feature: the Performance Matrix.

![TMX Example Pmatrix](http://www.opennms.org/w/images/e/ef/Tmx-matrix.png)

The OpenNMS Pmatrix display provides a matrix of cells each containing the results of real time calculations on data collected by OpenNMS. It doesn't look at the stored data, instead it uses the <a href="http://www.opennms.org/wiki/Performance_Data_TCP_Export">OpenNMS Performance Data Export</a> feature. That feature allows for the transmission of collected data via a TCP socket. The Pmatrix code listens for this data, and if it finds a match it adds the data to the matrix. A variety of averaging functions can be selected, and the overall trend of the data (up or down) is also displayed.

For example, the data exporter may send an XML block that looks like this:

    <dataValues>
        <owner>64.2.142.187</owner>
        <path>/opt/opennms/share/rrd/response/64.2.142.187/icmp.rrd</path>
        <timestamp>1427391996000</timestamp>
        <values>50922.0</values>
    </dataValues>

The Pmatrix code looks at the path and compares it to its configuration. If the path matches one of the configured data points, the data is added to that cell.

Note that as the matrix is computed dynamically, restarting OpenNMS will cause the data to be lost. Since the Pmatrix was designed to look at real time data, this isn't a huge issue, but Pmatrix can be configured to periodically store the data so that when it is restarted it can reload the previous state.
 
Pmatrix can run stand alone in a separate jetty web server or as a vaadin-dashlet which displays within the OpenNMS dashboard. A video presentation describing the Pmatrix use case is available [here](http://opennms.co.uk/wordpress/2014/04/29/opennms-pmatrix-making-a-noc-more-like-a-trading-floor/)

PLEASE NOTE - THIS DOCUMENTATION STILL REQUIRES SOME WORK BUT SHOULD BE GOOD ENOUGH TO GET GOING

##  Documentation

The following documentation is available

[[installing the Pmatrix application in OpenNMS]] describes how to run the pmatrix application as a dashlet within the OpenNMS UI.

[[Configuring Pmatrix Tables]] describes how to configure OpenNMS and Pmatrix to display data.

### Running Pmatrix in a stand alone Jetty Server
[[Setting up a Jetty Web Server for Pmatrix]] describes setting up jetty to run the Pmatrix display
[[Deploying Pmatrix to Jetty]] describes installing the Pmatrix display on jetty

### Developers
[[Developing and or building Pmatrix]] describes how to check out and build the project from source

## Limitations

At the moment, Pmatrix can not perform mathematical operations on the data received. Thus if, say, server load average is being collected where "123" means a load average of "1.23", there is no way to display that as "1.23" - it will show up as "123". As Pmatrix operates on the raw values, there is no functionality to take a delta, such as in the case of counters, so it is of limited usefulness when dealing with them. Also, it is currently not possible to combine two values into one. If enough interest in the Pmatrix feature is generated, these are things that can be added in the future. 