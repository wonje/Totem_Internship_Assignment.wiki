## What is TotemSpringMVC4?
TotemSpringMVC4 allows you to read data from the given data set. Then store all of the data into Cassandra Database and display it as Highcharts on jsp file. The Highcharts will show Watts over time depending on devices. Also, the inserted data to Cassandra during 5 minutes will be stored into PostgreSQL as an average value depending on totem devices. Then, it also will be shown as Highcharts on jsp file.

## Overview
>Ubuntu 16.04.2 LTS
- This is used for the OS to run TotemSpringMVC4 project.

>Oracle JDK 1.8
- This makes TotemSpringMVC4 project available to run java sources.

>Intellij
- This is IDE that you may use to run this project.

>Apache Tomcat 8
- This is a web server to run TotemSpringMVC4 project.

>Cassandra
- This is a database system to store all of date set.

>PostgreSQL
- This is a database system to store average data values depending on totem devices.


## Getting Started
>Environment Setup
- You can refer "Readme.md" for this project. 
### 1. Spring MVC Framework
### 2. Apache Tomcat 8
### 3. Data Agent

## Role of APIs
> RESTful API
> The port number is 8088

1. http://localhost:8088/

Default website. The dispatcher servlet on Spring MVC calls it if the tomcat server on.

2. http://localhost:8088/deviceInfo 

>@RequestMapping(value = "/deviceInfo", method = RequestMethod.GET, params = {"startTime", "endTime"})

Request query "SELECT * FROM totem.deviceInfo WHERE timestamp >= 'startTime' AND timestamp <= 'endTime' ALLOW FILTERING;" to Cassandra.
>@RequestMapping(value = "/deviceInfo", method = RequestMethod.POST)

Request query "INSERT INTO totem.deviceInfo (totemDevice, timeStamp, datePartition, date, amp, volt) VALUES (?,?,?,?,?,?) IF NOT EXISTS;" to Cassandra.

3. http://localhost:8088/postgre

>@RequestMapping(value = "/postgre", method = RequestMethod.GET)

Request query "SELECT * FROM deviceInfo WHERE timestamp >= '0' AND timestamp <= 'currentTime' ORDER BY timestamp ASC" to PostgreSQL.