
Continuous Deployment service in Azure App Services offers the ability to merge the latest code changes to an Azure-hosted environment from GitHub. It helps to seamlessly update the Azure services without the need for a new deployment.

**Continuous deployment in Azure App Services**

Please follow below steps to deploy the latest changes to the app service:

- Log in to the Azure portal for your subscription.

- Select App Services from left menu blade

![Azure app service menu blade](Images/Azure-appservice-menu.png)

- Search and select the App Service name (search for the base resource name) which is created during the first deployment. For e.g. timetally.azurewebsites.net

- Select Deployment Center under menu blade

![Deployment center in Azure app service](Images/Deployment-center.png)

- Click on Sync to synchronize the latest bits from the GitHub master branch

![Sync GitHub deployment](Images/sync-github.png)

Note: please make sure that the Repository name is pointing to the correct OfficeDev repo git path.

- Wait for sync operation's success response.