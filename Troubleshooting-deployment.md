## Problems deploying to Azure

### 1. Resource location doesn't support Application Insights
![Error when Application Insights is not supported](images/troubleshooting_appinsights_location.png)
```
The subscription is not registered for the resource type 'components' in the region '<region>'. Please re-register for this provider in order to have access to this location.
```
* Creating resources of type "microsoft.insights/components" failed with status "Conflict"

To resolve this issue, create the resource group in a location where Application Insights is available. For an up-to-date list of these locations, refer to https://azure.microsoft.com/en-us/global-infrastructure/services/?products=monitor, under "Log Analytics".

### 2. App service name already exists
![Error when app service name is not available](images/troubleshooting_appservice_conflict.png)
```
Website with given name <name> already exists.
```
* Creating resources of type "Microsoft.Web/sites" failed with status "Conflict"

To resolve this issue, choose a different "Base Resource Name". You can check if your desired name is available by going to the page to [create a new web app](https://portal.azure.com/#create/Microsoft.WebSite) in the Azure Portal. Enter your desired name in the "App name" field. An error message will appear if the name you have chosen is taken or invalid.

## Problems installing the app in Teams

## Not covered?

Please create an issue [here](https://github.com/OfficeDev/microsoft-teams-stickers-app/issues/new). Thank you!