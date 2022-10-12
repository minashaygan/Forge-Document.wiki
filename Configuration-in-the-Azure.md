# Configuration

> In this section, you have to set up your forge and azure application. Please make sure you follow the steps correctly.

You need to add some new application settings. 
1. name:<ADAPTER_TYPE>,
   value: azure
2. name: <ASSET_ROOT>,
   value: go to storage account -> static website -> copy the primary endpoint -> past it in ASSET_ROOT part
3. name: <ASSET_URL_PREFIX>,
   value: <STATIC_WEBSITE/assets>
4. name: <AZURE_APPLICATION_SECRET>,
   value: You copied the value in Azure Active Directory documentation from [certificate](https://github.com/minashaygan/Test/wiki/Create-application-in-the-Azure-active-directory-(Azure-AD)) part
5. name <AZURE_CLIENT_ID>,
value: got to Azure directory -> Enterprise applications -> choose your application -> copy Application ID and past it in value of `AZURE_CLIENT_ID`
6. name:<AZURE_SUBSCRIPTION_ID>,
   value: Please read the [Get Subscriptions ](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id) document to find the value of this part
7. name:<AZURE_TENANT_ID>,
   value: Please read the [Get tenant](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id) document to find the value of this part.
8. name: <AZURE_TSI_ENV>, 
value: `https://1de59eb2-c417-4484-801f-c6539152e4f9.env.timeseries.azure.com/timeseries/query?api-version=2020-07-31&storeType=WarmStore`
9. name: <CORS>,
value: *
10. name: <ENV>,
value: prod
11. name: <FORGE_API_URL>,
value: `https://developer.api.autodesk.com`
### the value of this part is in the forge developer app
12. name: <FORGE_CALLBACK_URL>,
value: <YOUR_APP_URL>/oauth/callback. (**You can find it in the forge developer portal**)
13. name: <FORGE_CLIENT_ID>,
value: You have to copy the value from the forge portal
14. name: <FORGE_CLIENT_SECRET>,
value: You have to copy the value from the forge portal
>
***

15. name: <FORGE_DOC_URN>
value:
16. name: <FORGE_ENV>
value: AutodeskProduction
17. name: <LMV_URL>
value: past this value (https://autodeskviewer.com/viewers/latest)
 


 