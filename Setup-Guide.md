# Overview

This guide will walk you through a step-by-step experience for configuring the Call Notification Service in your Azure tenant. Using the instructions below, you will use the **Deploy to Azure** button which will create all the necessary Azure resources automatically. You'll configure the application settings for the service and import this project code into your .NET solution.

# Deployment

Using the instructions below, your Azure tenant will have the following resources automatically provisioned:

- Azure Function w/consumption-based hosting plan
- Storage account
- Cosmos DB no SQL consumption-based account

1. Click the **Deploy to Azure" button:

   [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fjasonshave%2FCallNotificationService%2Fmaster%2Fdeployment%2Fdeploy-to-azure.json%3Ftoken%3DGHSAT0AAAAAAB27NMTHVT2LE6LEJYW7JGMMY3QJ2QA)

2. Locate your resource group where your Function has been deployed and verify everything has been created successfully.

# Configuration

1. Click on your Cosmos DB instance, click **Keys**, then click the **copy to clipboard** button and save it somewhere temporarily until you configure all the settings for your Azure Function.

   ![image](https://user-images.githubusercontent.com/28457536/202245408-fddb7cc5-68a1-4a17-ae28-626d52eb15ae.png)

2. Locate your existing Azure Communication Service instance in the Azure portal, click on **Keys** then click the **copy to clipboard** and save it somewhere temporarily as well.

   ![image](https://user-images.githubusercontent.com/28457536/202247839-9138164a-170a-430f-b276-f4d39041d11f.png)

3. Click on your Azure Function, then click the **Configuration** section
   
   ![image](https://user-images.githubusercontent.com/28457536/202244557-3c2e1afa-ef2a-4793-8736-2b08abfedb9b.png)

4. Click **New application setting** and enter the **Name** and **Value** data for each of the following items:

   | Name | Value | Description |
   | ---- | ----- | ----------- |
   | `ACS:ConnectionString` | [your-saved-acs-connection-string] | Used by CNS to obtain an application Id |
   | `CosmosDbConfiguration:ConnectionString` | [your-saved-cosmosdb-connection-string] | Used to save registrations and notifications |

... WIP