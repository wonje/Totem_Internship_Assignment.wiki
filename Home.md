## What is TotemSpringMVC4?
TotemSpringMVC4 allows you to read data from the given data set. Then store all of the data into Cassandra Database and display it as Highcharts on jsp file. The Highcharts will show Watts over time depending on devices. After that, every 5 minutes the input data during 5 minutes will be stored into PostgreSQL as an average value depending on totem devices. Then, it also will be shown as Highcharts on jsp file.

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
> It shows Highcharts for watts over time using collected data set. Moreover, it serves average watts depending on devices with collected data during every 5 minutes.