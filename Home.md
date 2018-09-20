# TADDM Now
This project is created for integration between IBM TADDM discovery and ServiceNow CMDB.

## ESX identification
For VMware ESX CS/Servers, the default identification engine uses "ESX Server Rule" for identification. This rule simply uses correlation_id because ServiceNow discovery sets this value to some unique value (possibly the UUID). TADDM Now uses the TADDM GUID for the correlation_id value. If TADDM Now is the only data source setting this field, then the integration will work fine and updates will occur as expected. However, if ServiceNow discovery (or another data source) is changing this value to something else, duplicates will be introduced. In this case, consider disabling the identification rule or enhancing it.
## Skipping duplicates during identification
When the CMDB identifies duplicate CIs, either during CI identification or during a background job, the CIs will have the Discovery Source set to “Duplicate”. By default, during CI identification, any CIs marked as duplicate are skipped. Put another way, they are ignored. This will cause a new CI to be created with the same name, essentially introducing another duplicate. In order to change this default behavior, the property glide.identification_engine.skip_duplicates can be set to false.
 
Once this property is set to false, an error is generated during identification if there are existing duplicates, rather than having a new CI created. Once the duplicate issue is resolved, the CI will be updated as would be expected.
For more details about all the properties installed with Identification and Reconciliation, see the ServiceNow documentation.

[https://docs.servicenow.com/bundle/geneva-it-service-management/page/product/configuration_management/reference/r_PropsIWIdenAndReconcil.html](https://docs.servicenow.com/bundle/geneva-it-service-management/page/product/configuration_management/reference/r_PropsIWIdenAndReconcil.html)

## Detecting duplicates
Occasionally, TADDM CS/Server duplicates make it in to ServiceNow. One way to detect this situation is when the GUID field of a record in ServiceNow changes during a particular run. If you run the CS/Server data source and transform twice in row and you see updates being made during the second run, it could be the GUID value that is changing.

