When ingesting data, its important to think about how its going to be represented and who's using it.  In most cases, there's a lot of commonality between log files which should be represented in a common and standardised way.  It makes it easier for everyone if they know what the field name is that represents the device host name rather than finding its 'host' in one index, 'hostname' in another, etc.   The same principal applies for standard name formats to apply to document types, identifications of vendors, products, etc.

HP Arcsite (In its Arcsite company days) defined a Common Event Format where they list standard fields they've come across.  Distilled down with some changes as a start point, its used within the Elasticsearch templates and Logstash configurations.

### Naming Concepts
Some key points to distinguish are with relation to the granularity of event:
* eventSource - The place within the application rasing the event, such as the method, line number, etc
* processName - The process or service that's raising the event - For when there's multiple processes on the host or where a component or other coarser grained identifier is required
* applicationProduct - The application in which the process runs and the eventSource occurs
* deviceHostName - This isolates to a VM or something with an IP

The origin of the event can be defined as:

* device - The appliance or host that is raising the event
* application - The software product raising the event.   Where the device is an appliance (Eg Brocade vm based load balancer) this level is not required as its implicit and synonymous with the device.
* source - Where the event is about communication this is the point of communication source, e.g. a proxy is the device with the source being the host that originates the communication to it.
* destination - Where the communication is going to, ie the end point.

### Naming and Formatting Standards
Create a definition for the standard naming of application vendor, product, document type, etc.   The ones included here are document types of:
* wmisserver - IS server log
* wmisosgi - IS OSGI log
* wmisstats - IS Stats file
* wmmwsfull - MWS _full.log file
* wmumnirvana - Universal Messaging server instance nirvana log file

Etc

### Field standard naming

|Field Name|Data Type|Meaning|
|---|---|---|
|@timestamp|date (timestamp)|The time at which the event related to the activity occured. Note the timestamp at which the event was received is not recorded.|
|applicationProtocol|string|Application level protocol, example values are: HTTP, HTTPS, SSHv2, Telnet, POP, IMAP, IMAPS, etc.|
|applicationProduct|string|Product used within the device following Naming and Formatting Standards |
|applicationVendor|string|Vendor of the application following Naming and Formatting Standards|
|applicationVersion|string|Version of the product, e.g. 9.10, 1604, etc|
|baseEventCount|integer|A count associated with this event - How many times was this same event observed?|
|bytesIn|integer|Number of bytes transferred inbound. Inbound relative to the source to destination relationship, meaning that data was flowing from source to destination.|
|bytesOut|integer|Number of bytes transferred outbound. Outbound relative to the source to destination relationship, meaning that data was flowing from destination to source.|
|deviceAction|string|Action mentioned in the event.|
|deviceAddress|ip|Identifies the device that an event refers to in an IP network. The format is an IPv4 address. Example: “192.168.10.1”|
|deviceDnsDomain|string|The DNS domain part of the complete fully qualified domain name (FQDN).|
|deviceHostName|string|The format should be a fully qualified domain name associated with the device node, when a node is available. Examples: “host.domain.com” or “host”.|
|deviceProduct|string|Product used to form the device following Naming and Formatting Standards |
|deviceVendor|string|Vendor of the device following Naming and Formatting Standards|
|deviceVersion|string|Version of the device|
|destinationAddress|ip|Identifies destination that the event refers to in an IP network. The format is an IPv4 address. Example: “192.168.10.1”|
|destinationHostName|string|Identifies the destination that an event refers to in an IP network. The format should be a fully qualified domain name associated with the destination node, when a node is available. Examples: “host.domain.com” or “host”.|
|destinationMacAddress|string|MAC Address as Six colon-separated hexadecimal numbers. Example: “00:0D:60:AF:1B:61”|
|destinationNtDomain|string|The Windows domain name of the destination address.|
|destinationPort|integer|The valid port numbers are between 0 and 65535.|
|destinationProcessName|string|The name of the process which is the event's destination. For example: "telnetd", or "sshd".|
|destinationUserId|string|Identifies the destination user by ID. For example, in UNIX, the root user is generally associated with user ID 0.|
|destinationUserPrivileges|string|The allowed values are: “Administrator”, “User”, and “Guest”. This identifies the destination user's privileges. In UNIX, for example, activity executed on the root user would be identified with destinationUserPrivileges of “Administrator”. This is an idealized and simplified view on privileges and can be extended in the future.|
|destinationUserName|string|Identifies the destination user by name. This is the user associated with the event's destination. E-mail addresses are also mapped into the UserName fields. The recipient is a candidate to put into destinationUserName.|
|duration|integer|The duration of the event, normally determined by endTime-startTime. Used when endTime is not supplied within the event. The unit of time, normally ms but could be seconds, etc, is implied by the type of event and the device supplying it.|
|endTime|date (timestamp)|The time at which the activity related to the event ended. The format is MMM dd yyyy HH:mm:ss or milliseconds since epoch (Jan 1st 1970). An example would be reporting the end of a session.|
|eventCategory|string|Represents the category assigned by the originating device. Devices often use their own categorization schema to classify events. Example "/monitor/disk/read"|
|eventMessage|string|An arbitrary message giving more details about the event. Multi-line entries can be produced by using \n as the new-line separator.|
|eventOutcome|string|The outcome of the event - usually 'success' or 'failure'.|
|eventSource|string|The source of the event within the application. This could be an application class/method or anything which makes sense when using this reference to diagnose the error by looking into the source code.|
|fileName|string|Name of the file. |
|fileSize|integer|Size of the file.|
|processName|string|The process or service responsible for generating this event.|
|reason|string|The reason an audit event was generated. For example "Bad password" or "Unknown User". This could also be an error or return code. Example: "0x1234"|
|requestMethod|string|The method used to access a URL. Possible values: “POST”, “GET”, ...|
|requestClientApplication|string|The User-Agent associated with the request.|
|requestQuery|string|The query parameters from a request, excluding protocol and host, eg "uploadID=123"|
|requestURL|string|In the case of an HTTP request, this field contains the URL accessed. The URL should contain the protocol as well, e.g., “http://www.security.com”|
|responseCode|string|Event code indicating the state of the response, for HTTP this would be 200, 500, 404, etc.|
|severity|string|Severity of the error which are usually, but not constrained to: TRACE, DEBUG, INFO, WARN / ALERT, ERROR, FATAL|
|sourceAddress|ip|Identifies the source that an event refers to in an IP network. The format is an IPv4 address. Example: “192.168.10.1”|
|sourceHostName|string|Identifies the source that an event refers to in an IP network. The format should be a fully qualified domain name associated with the source node, when a node is available. Examples: “host.domain.com” or “host”.|
|sourceMacAddress|string|Six colon-separated hexadecimal numbers. Example: “00:0D:60:AF:1B:61”|
|sourceNtDomain|string|The Windows domain name for the source address.|
|sourcePort|integer|The valid port numbers are 0 to 65535.|
|sourceUserPrivileges|string|The allowed values are: “Administrator”, “User”, and “Guest”. It identifies the source user's privileges. In UNIX, for example, activity executed by the root user would be identified with sourceUserPrivileges of “Administrator”. This is an idealized and simplified view on privileges and can be extended in the future.|
|sourceUserId|string|Identifies the source user by ID. This is the user associated with the source of the event. For example, in UNIX, the root user is generally associated with user ID 0.|
|sourceUserName|string|Identifies the source user by name. E-mail addresses are also mapped into the UserName fields. The sender is a candidate to put into sourceUserName.|
|startTime|date (timestamp)|The time when the activity the event referred to started. The format is MMM dd yyyy HH:mm:ss or milliseconds since epoch (Jan 1st 1970).|
|transportProtocol|string|Identifies the Layer-4 protocol used. The possible values are protocol names such as TCP or UDP.|
