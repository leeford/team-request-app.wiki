# Prerequisites

Before you proceed, please ensure you have read the Solution overview to understand the app.

Once you are happy, you will need to have the following to proceed _before_ deployment:

* An Azure **Resource group** created within an Azure **Subscription** in the tenant you wish to deploy the app in to
* An Azure AD **User account** in the tenant the app will be deployed in to, with the following:
  * `Global administrator` Azure AD role
  * `Contributor` or `Owner` Azure role of the **Resource group** (mentioned above)
* An Azure AD **App registration** with some delegated permissions granted
* The latest release of the app found [here](https://github.com/leeford/team-request-app/releases)

> All the above needs to be in the *same* Azure tenant and *same* Azure AD User account, you cannot deploy across tenants or with a mix of users

## Azure Resource Group
To deploy this app in to Azure, you will need to have a (preferably empty) **Resource group** to contain it. This can be done via Azure CLI or the Azure Portal.

### Azure CLI
1. Login to Azure CLI on your machine or at https://shell.azure.com
2. Run the following to create the resource group. Specify the **Name** and **Location** (region) you wish to use
    ```azurecli
    az group create --name "<Name>" --location "<Location>"
    ```
    ![image](https://user-images.githubusercontent.com/472320/129585728-1d511747-f276-472c-ac29-550ee1d74bde.png)
### Azure Portal

1. Login in to the [Azure Portal](https://portal.azure.com)
2. Go to **Resource groups** and select **Create**. Choose the **Subscription** the app should be billed against, a **Name** of the **Resource group** and **Region**
    ![image](https://user-images.githubusercontent.com/472320/127925004-31b915b6-14d4-46d7-8e5d-9e399d55ed5e.png)
3. **Review** then **Create** the **Resource group**
4. View the **Resource group** you created and note down the **Subscription ID** and **Name**

    ![image](https://user-images.githubusercontent.com/472320/127925376-abf2c249-9232-4971-b44e-35a3a6e33fc1.png)
5. All done


## Azure AD App Registration
This grants users access to the app via their existing Teams sign-on. A full explanation of the concept can be found [here](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/auth-aad-sso). This can be done via Azure CLI or the Azure Portal.

> Whilst this process could be automated, I have left this manual for a few reasons. 1. The user deploying the app may have permission to do that, but not create the App registration. 2. The app is granted permission to organisational resources (user profile) - I feel a user should be creating the apps and consenting to this rather than part of an automated process

### Azure CLI
1. Login to Azure CLI on your machine or at https://shell.azure.com
2. Ensure the shell you are using is set to `PowerShell` and not `Bash`
3. Run the following script:
   
    ```azurecli
    # Create resource access manifest
    '[
        {
            "resourceAppId": "00000003-0000-0000-c000-000000000000",
            "resourceAccess": [
                {
                    "id": "7427e0e9-2fba-42fe-b0c0-848c9e6a8182",
                    "type": "Scope"
                },
                {
                    "id": "e1fe6dd8-ba31-4d61-89e7-88639da4683d",
                    "type": "Scope"
                },
                {
                    "id": "37f7f235-527c-4136-accd-4a02d197296e",
                    "type": "Scope"
                },
                {
                    "id": "64a6cdd6-aab1-4aaf-94b8-3cc8405e90d0",
                    "type": "Scope"
                },
                {
                    "id": "14dad69e-099b-42c9-810b-d002981feec1",
                    "type": "Scope"
                }
            ]
        }
    ]' | Out-File -Path resourceAccessManifest.json
    # Create app
    $app = (az ad app create --display-name team-request-app-client --required-resource-accesses resourceAccessManifest.json) | ConvertFrom-Json
    # Create OAuth2 manifest
    '[
        {
            "adminConsentDescription": "Teams can call the apps web APIs as the current user",
            "adminConsentDisplayName": "Teams can access the users profile",
            "id": "4724bead-613f-4457-a8c7-dcf29daa6e9c",
            "isEnabled": true,
            "lang": null,
            "origin": "Application",
            "type": "Admin",
            "userConsentDescription": "Teams can call this apps APIs with the same rights as you have",
            "userConsentDisplayName": "Teams can access your profile and make requests on your behalf",
            "value": "access_as_user"
        }
    ]' | Out-File -Path oauth2PermissionsManifest.json
    # Disable existing OAuth 2 permissions
    $disabledOAuth = $app.oauth2Permissions
    $disabledOAuth[0].isEnabled = 'False'
    ConvertTo-Json -InputObject @($disabledOAuth) | Out-File -Path oauth2PermissionsDisabledManifest.json
    az ad app update --id $app.objectId --set oauth2Permissions=@oauth2PermissionsDisabledManifest.json
    # Update app with new OAuth 2 permissions and 
    az ad app update --id $app.objectId --set oauth2Permissions=@oauth2PermissionsManifest.json
    # Create pre authorised applications (Teams)
    az rest --method PATCH --uri "https://graph.microsoft.com/v1.0/applications/$($app.objectId)" --headers "Content-Type=application/json" --body "{api:{preAuthorizedApplications:[{appId:'1fec8e78-bce4-4aaf-ab1b-5451cc387264',delegatedPermissionIds:['4724bead-613f-4457-a8c7-dcf29daa6e9c']},{appId:'5e3ce6c0-2b1f-4285-8d4b-75ee78787346',delegatedPermissionIds:['4724bead-613f-4457-a8c7-dcf29daa6e9c']}]}}"

    # Return required details
    $account = (az account show) | ConvertFrom-Json

    "Appplication (cient) ID: $($app.objectId), Directory (tenant) ID: $($account.tenantId)"

    ```
4. At the end of the output there should be a an application and directory ID, copy these
   ![image](https://user-images.githubusercontent.com/472320/129629017-992cfd13-d016-485f-82c0-a5cc9c8fdba6.png)

### Azure Portal

1. Login in to the [Azure Portal](https://portal.azure.com) of the tenant where your users will reside
2. Under **Azure Active Directory > App registrations**, select **New registration**
3. Give the application a name e.g. `request-team-app-client` and set **Who can use this application or access this API?** to `Single tenant` and select **Register**

    ![image](https://user-images.githubusercontent.com/472320/127920849-b58b9f70-33bd-4603-9545-e90612d7bf68.png)
4. Take a note of the **Application (client) ID** and **Directory (tenant) ID** once created

   ![image](https://user-images.githubusercontent.com/472320/127916691-db3af745-1a44-4d3e-a842-7431365e5b6d.png)
5. Under **API permissions** add the following Microsoft Graph permissions

    | Permission     | Type      |
    | -------------- | --------- |
    | email          | Delegated |
    | offline_access | Delegated |
    | openid         | Delegated |
    | profile        | Delegated |
    | User.Read      | Delegated |

    ![image](https://user-images.githubusercontent.com/472320/127917244-8fe2b19f-7f89-4471-a21b-1fc2c761af94.png)

6. Once added, select **Grant admin consent for...**. You should have green ticks against all permissions
    ![image](https://user-images.githubusercontent.com/472320/127917538-4ce4bc03-b24d-42f5-8d32-72a7f82421da.png)

7. Next, head to **Expose an API** and select **Add a scope**. Accept the pre-defined **Application ID URI** and then complete scope as:
   * **Scope name**: `access_as_user`
   * **Who can consent?**: `Teams can access the user’s profile.`
   * **Admin consent display name**: `Admins`
   * **Admin consent description**: `Teams can call the app’s web APIs as the current user.`
   * **User consent display name**: `Teams can access your profile and make requests on your behalf.`
   * **User consent description**: `Teams can call this app’s APIs with the same rights as you have.`

    Select **Add scope** once completed

    ![image](https://user-images.githubusercontent.com/472320/129577670-3583239b-973c-441c-8921-8912d86f20d3.png)

    ![image](https://user-images.githubusercontent.com/472320/127919804-8a8f9d15-6087-4d9f-9411-1832d951c39e.png)

    > Once the app is deployed in Azure, you will need to come back here to re-configure the **Application URI**
8. Finally, select **Add a client application**. Add both of the following **Client IDs** and check the authorised scope `access_as_user` you created in the previous step:
	* 5e3ce6c0-2b1f-4285-8d4b-75ee78787346
	* 1fec8e78-bce4-4aaf-ab1b-5451cc387264

    ![image](https://user-images.githubusercontent.com/472320/129581311-63174530-e185-4be3-bb3d-b68f8a565908.png)
    ![image](https://user-images.githubusercontent.com/472320/129581063-5a28a372-accb-4f43-8436-06021e44be30.png)

9. That's it for now

# Deployment

Deployment is done by using a PowerShell script to deploy and configure the app in Azure. After completing the prerequisites, you should have the following:

* **Name** of the **Resource group**
* **Subscription ID** that the **Resource group** is part of
* **Application (client) ID** and **Directory (tenant) ID** of the **Azure AD App registration**

1. Ensure you have downloaded the latest release of `team-request-app-v*.zip` from [here](https://github.com/leeford/team-request-app/releases)
2. Extract the `team-request-app-v*.zip` to a folder
3. Under the `deployment` folder, edit `deploymentTemplate.parameters.json` with the following

    | Parameter Name        | Value                                                                                                                                                                                                                                                   |
    | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | `appClientId`         | **Application (client) ID** of the **Azure AD App registration**                                                                                                                                                                                        |  |
    | `appTenantId`         | **Directory (tenant) ID** of the **Azure AD App registration**                                                                                                                                                                                          |
    | `azureResourcePrefix` | Naming prefix for each component in Azure. E.g. If configured as `team-request-app`, Cosmos DB would be called `team-request-app-cosmos`. It is important to use something unique to your environment as some components require a globally unique name |

   ![image](https://user-images.githubusercontent.com/472320/129019526-62e9fa2c-fcbf-4ab8-bc65-3c447d99f6e1.png)

   Once updated, save the file.

4. Open up a PowerShell prompt and navigate to the `deployment` directory in the extracted directory. Run the following command replacing the `SubscriptionId` and `ResourceGroup` values with your own. This script can take 15-20 minutes to run as the Cosmos parts take time to complete (be patient)

    ```pwsh
    ./deploy.ps1 -SubscriptionId <Subscription ID> -ResourceGroup <Resource Group Name>
    ```

    ![image](https://user-images.githubusercontent.com/472320/129019657-1aaf47b2-e298-4476-9373-dd82cc66c937.png)

   > This requires the latest version of [Az PowerShell module](https://www.powershellgallery.com/packages/Az) to be installed first. I have only tested this in PowerShell 7 (Core). It may or may not work in Windows PowerShell

   If the deployment has succeeded, you should see a `DEPLOYMENT SUCCESSFUL` message. Once complete, either delete or keep the parameter file safe as it contains your IDs and client secret.

   ![image](https://user-images.githubusercontent.com/472320/129019766-991bf181-29db-48f2-b948-98733230adcc.png)

# Post Deployment Script
There are a few more steps to complete after running the deployment script.

## Update Client AD App
Whilst creating the client Azure AD App registration, there was something we could not do until we had finished deployment, which was to add the **Application ID URI**.

1. Login in to the [Azure Portal](https://portal.azure.com) again
2. Go to the **Resource group** when the app was deployed to
3. Find the **App service** and copy the **URL** without the `https://`. It should be something like `*-webapp.azurewebsites.net`

   ![image](https://user-images.githubusercontent.com/472320/128570049-4739b3a6-caae-4808-ad23-7e513d3b2e51.png)

4. Now, find the "client" Azure AD App registration you created earlier under **Azure Active Directory > App registrations**
5. Under **Expose an API** modify the **Application ID URI** to include the **URL** you just copied. The format needs to be `api://*-webapp.azurewebsites.net/<Existing App ID>`

   ![image](https://user-images.githubusercontent.com/472320/128568373-0dd29847-3de4-4bc5-a4d9-d83d16d070f2.png)

## Install Teams App
The deployment script should have generated a `teamsApp.zip` file under the `deployment` folder. This needs to be uploaded in to Teams. This can be done multiple ways:

* [Upload the app in the Teams Admin Centre](https://docs.microsoft.com/en-us/MicrosoftTeams/upload-custom-apps)
  
   ![image](https://user-images.githubusercontent.com/472320/128570249-43e84ba4-0877-40fc-b796-9fa250854e8e.png)
   
   It should then appear under apps

   ![image](https://user-images.githubusercontent.com/472320/128570538-01fce32e-dea8-42b3-a2aa-7b0974fea83e.png)

* [Sideload the app from within Teams](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/apps-upload#upload-your-package-into-a-team-using-the-apps-tab)

   ![image](https://user-images.githubusercontent.com/472320/128570823-20fad0ac-74f0-4376-962b-cd44f6a500d8.png)

   ![image](https://user-images.githubusercontent.com/472320/128570871-47551214-1ef2-45b7-8e7c-270b882ab761.png)
   
# Wrap Up
You should now have completed the full deployment. If you have installed the Teams app, when choosing the app, it should sign you in and you should have a request form

![image](https://user-images.githubusercontent.com/472320/129020140-51905c1f-185c-4c47-a7b0-2412c55a1c9d.png)

(You may need to reload the app a couple of times on first run for it to appear correctly)