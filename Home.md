# TADDM Now
This project is created for integration between IBM TADDM discovery and ServiceNow CMDB. As of September 2018, this project was developed on Jakarta version of ServiceNow.

## Deploy Instructions
* Enable Configuration Management for Scoped Apps (CMDB)
    * System Definition > Plugins
    * Click Configuration Management for Scoped Apps (CMDB)
    * Activate/Upgrade > Activate
* Open Application Studio
* Import From Source Control
    * URL: https://github.com/doormat18/taddmnow.git
    * User name: <your github account>
    - Password: <your github password>
* Click application TADDM Now
* Open Data Sources, either in Application Studio or outside but within TADDM Now application scope
* If MID server is needed for ServiceNow to reach TADDM DB, define MID Server
    * [MID Server Installation](https://docs.servicenow.com/bundle/london-servicenow-platform/page/product/mid-server/concept/c_MIDServerInstallation.html)
    * If TADDM DB is DB2, configure MID Server for DB2 connection
* Edit TADDM CompSys data source values to match your environment
    * Test Load 20 Records, resolve any issues in the data source values
* Load all records
* Run TADDM CompSys transform map

## ESX identification
For VMware ESX CS/Servers, the default identification engine uses "ESX Server Rule" for identification. This rule simply uses correlation_id because ServiceNow discovery sets this value to some unique value (possibly the UUID). TADDM Now uses the TADDM GUID for the correlation_id value. If TADDM Now is the only data source setting this field, then the integration will work fine and updates will occur as expected. However, if ServiceNow discovery (or another data source) is changing this value to something else, duplicates will be introduced. In this case, consider disabling the identification rule or enhancing it.
## Skipping duplicates during identification
When the CMDB identifies duplicate CIs, either during CI identification or during a background job, the CIs will have the Discovery Source set to “Duplicate”. By default, during CI identification, any CIs marked as duplicate are skipped. Put another way, they are ignored. This will cause a new CI to be created with the same name, essentially introducing another duplicate. In order to change this default behavior, the property glide.identification_engine.skip_duplicates can be set to false.
 
Once this property is set to false, an error is generated during identification if there are existing duplicates, rather than having a new CI created. Once the duplicate issue is resolved, the CI will be updated as would be expected.
For more details about all the properties installed with Identification and Reconciliation, see the ServiceNow documentation.

[https://docs.servicenow.com/bundle/geneva-it-service-management/page/product/configuration_management/reference/r_PropsIWIdenAndReconcil.html](https://docs.servicenow.com/bundle/geneva-it-service-management/page/product/configuration_management/reference/r_PropsIWIdenAndReconcil.html)

## CI identification duplicates
There could be a situation where the ServiceNow CI Identification process will attempt to merge two Server CIs from TADDM into one Server CI in ServiceNow. There is special code in the CS/Server transform map to catch this and prevent the second update that would change the GUID. In the log, you will see a message such as:

`TADDM import CI: ServerName (<ServerGUID>) will not have a record in the CMDB due to mismatched source/target guids: <SourceGUID>/<TargetGUID>`

In this case, the first CI in to the CMDB wins (<TargetGUID> in the example above). If the situation causing the duplicates are resolved in TADDM this may cause the desired GUID to change in TADDM. In this case, the GUID in the CMDB must be changed manually to match TADDM and this will allow the data in CMDB to be updated.

