The [SolarWinds Orion Platform](https://www.solarwinds.com/orion) is a unified suite of network and system management products. Orion is installed on one or more servers in your organization's intranet. IT professionals in your organization interact with Orion primarily through the Orion website, which provides a single pane of glass for monitoring your IT infrastructure.

The [[SolarWinds Information Service (SWIS)|About SWIS]] is a data access layer for Orion. It has its own SQL-like language called SolarWinds Query Language (SWQL). SWIS provides a kind of application programming interface (API) for the Orion platform.

The **Orion SDK** is open source software that makes it easier for system administrators and developers to use SWIS. It can help you to automate processes, integrate with other products, or access information from Orion. The Orion SDK includes **SWQL Studio**, which is a graphical query tool for running SWQL queries. It also includes the [[SwisPowerShell PowerShell module|PowerShell]].

## Topics

* [[About SWIS]]
* [[SWQL Functions]]
* [[REST]] - Request and response formats
* [[PowerShell]] - How to access SWIS from Windows PowerShell
  * [[PowerOrion - A Module for PowerShell]]
* [[Alerts]] - How to get information about active alerts and alert configurations, acknowledge, add notes, import/export configuration
* [[Groups]]
* [[Creating custom properties]]
* [[Poller Types]]
* Network Performance Monitor
  * [[NPM Universal Device Pollers]]
  * [[How to assign specific poller to a node]]
  * [[How to distribute load between pollers]]
  * [[How to set polling parameters on a Node]]
  * [[How to specify interfaces, volumes, hw sensors, applications, components to be monitored on a Node]]
  * [[How to specify (SNMP) OIDs to be monitored on a Node]]
* Netflow Traffic Analyzer
  * [[NTA 4.0 Entity Model]]
* Network Configuration Manager
  * [[NCM Config Transfer]]
  * [[NCM Config Search]]
* IP Address Manager
  * [[IPAM API]]
* Server and Application Monitor
   * [[SAM Application Monitoring Templates]]
* Log Analyzer 
  * [Exporting log events](Exporting-Log-Manager-for-Orion-events)

[[Schema reference|http://solarwinds.github.io/OrionSDK/]]

[[More information about the SWIS query language and important entity types|https://thwack.solarwinds.com/docs/DOC-186990]]