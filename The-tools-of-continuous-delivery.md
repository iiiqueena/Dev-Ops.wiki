Continuous delivery is a set of practices, rather than a set of tools. Nevertheless, assembling the right tools is absolutely necessary to enable both the process and the communication between developers, test and QA staff, and sysadmins.
The tools that enable continuous delivery have one thing in common: they treat everything, including IT infrastructure, as code. That makes it possible to automate every part of the process, and it also means that developers and IT operations people can communicate in the same language, through the same tools.

1. Software-defined infrastructure 
* using configuration
* due to complex interactive component, we need a architecture to consider thoese network

2. monitoring
* short cycles —— short test cycles —— monitoring
* analyze data
Examples:Graphite, logstash, Nagios, Splunk

3. continuous integration
* easily catch bugs and fix
Examples:Jenkins, Hudson, Atlassian Bamboo, CruiseControl

4.version control
Examples: Jenkins, Hudson, Atlassian Bamboo, CruiseControl

5.code review
*note which changes are acceptable, and which are not, before merging the changes with the main code base.

6.Configuration management
*the developer’s environment, the test environment and the production environment be configured the same way


