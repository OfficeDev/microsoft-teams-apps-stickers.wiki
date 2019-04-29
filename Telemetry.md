The messaging extension and configuration web app log telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the Application Insights blade of the Azure Function and Azure App Service to view basic telemetry about your services, such as requests, failures, and dependency errors.

The messaging extension integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

The messaging extension logs a custom event `UserActivity` for every activity that it receives. The event has the following properties:
* Basic activity info: `ActivityId`, `ActivityType`, `ActivityName`
* Basic user info: `UserAadObjectId`
* Context of how it was invoked: `ConversationType`, `TeamId`, `SourceName`
* Teams client info: `Locale`, `Platform`

From this information you can calculate key metrics:
* How many unique active users (MAU, DAU)?
* How are users invoking the messaging extension?
* Which teams (team IDs) use custom stickers the most?