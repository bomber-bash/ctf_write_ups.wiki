In this scenario we are a SOC Analyst at CyberT and our client needs to ingest some logs from a custom source. 

To process data in Splunk the 1st step is to understand the data format and determine the relevant fields to extract.

The second step is to identify the sourcetype and apply the appropriate parsing rules. 

Step 3 is to configure props.conf and defines specific sourcetypes or data sources. 
`[source::/path/to/your/data] 
sourcetype = your_sourcetype`


Step 4 will define field extractions, make your own regex or use pre-built techniques to parse fields from data. 
`[your_sourcetype] 
EXTRACT-fieldname1 = regular_expression1 
EXTRACT-fieldname2 = regular_expression2`

Step 5, save and restart Splunk.

Step 6, verify your changes and rules are working as intended, monitor and update as needed. 
****************************************************************

Configuration files

inputs.conf: Defines data inputs and how to collect data from different sources.
`[monitor:///path/to/logfile.log]
sourcetype = my_sourcetype`

props.conf: Specifies parsing rules for different sourcetypes to extract fields and define filed extraction.
`[my_sourcetype] EXTRACT-field1 = regular_expression1 
EXTRACT-field2 = regular_expression2`

transforms.conf: Allows you to define field transformations and enrichments on indexed events.
`[add_new_field] REGEX = existing_field=(.*) FORMAT = new_field::$1`

indexes.conf: Manages the config of indexes in Splunk, including storage, retention policies, and access control. 
`[my_index] homePath = $SPLUNK_DB/my_index/db 
coldPath = $SPLUNK_DB/my_index/colddb 
thawedPath = $SPLUNK_DB/my_index/thaweddb 
maxTotalDataSizeMB = 100000`

outputs.conf: Specifies the destination and settings for sending indexed data to various outputs, such as remote Splunk instances or 3rd party systems. 
`[tcpout] defaultGroup = my_indexers 
[tcpout:my_indexers] 
server = remote_indexer:9997`

authentication.comf: Manages authentication settings and user authentication methods. 
`[authentication] 
authSettings = LDAP 
[authenticationLDAP] 
SSLEnabled = true`

Splnk also has various STANZA configs that define how data is processed and indexed. 
* `[sourcetype]`
*`TRANSFORMS`
*`REPORT`
*`EXTRACT`
*`TIME_PREFIX`
*`TIME_FORMAT`
*`LINE_BREAKER`
*`SHOULD_LINEMERGE`
*`BREAK_ONLY_BEFORE`
*`BREAK_ONLY_AFTER`
*`KV_MODE`

In this part we will create a simple Splunk app. 

Splunk apps are pre-packaged software modules or extensions that enhance the functionality of the Splunk platform, they provide specific sets of features. visualizations, and configurations tailored to meet the needs of various use cases and industries. 

Go to Splunk web page interface and click on Apps and Create App. Keep note of the Folder name which will map to `$SPLUNK_HOME/etc/apps/`. Then launch the application. 

In this section we will tackle creating proper event boundaries from a custom script `vpnlogs`

1st we have to place the script `vpnlogs` in our app folder `DataApp`

2nd we have to write in the inputs.conf (Which, defines data inputs and how to collect data from different sources.).
`[script:///opt/splunk/etc/apps/DataApp/bin/vpnlogs]
index = main
host = vpn_server
source = vpn
sourcetype = vpn_logs
interval = 5`
Here we run the `vpnlogs` every 5 seconds and send the output to the `main` index with sourcetype `vpn_logs` and host value as `vpn_server`

3rd we restart splunk `/opt/splunk/bin/splunk restart` and observe that the events are not splitting the logs accurately, the event boundaries are not properly displaying. 

4th we will obseve the logs and determine how to break the events appropriately, each event ends with `DISCONNECT` or `CONNECT`. We can use a site like regex101.com to test out our regex solution. Once we have our regex we can move to the next step. 

5th we can create a `props.conf` in the default directory in DataApp and add these lines:
`[vpn_logs]
SHOULD_LINEMERGE = true
MUST_BREAK_AFTER = (DISCONNECT|CONNECT)`
All lines merge and it must break after the regex pattern is matched. Now restart Splunk and view how the data properly displays. 




