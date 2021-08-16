Some configuration can be made to the app. This is achieved through modifying the `appConfig` container in Cosmos DB. A full breakdown of the schema can be found under [Database schema](https://github.com/leeford/team-request-app/wiki/Database-schema).

> This involves editing a JSON document, please ensure you are familiar with this before proceeding

# Obtain Access
During deployment access to Cosmos DB is locked down to only the Web App's IP addresses. This can be extended to include your own IP address temporarily

1. Login in to the [Azure Portal](https://portal.azure.com)
2. Go to **Resource groups** and find the Resource group the app was created under
3. Within the Resource group, look for the **Cosmos DB** resource (it should end in `-cosmos`) and navigate in to it
   ![image](https://user-images.githubusercontent.com/472320/129543688-3295c9b6-3ee8-408d-85e2-689dc8b4c5ae.png)

4. Under **Firewall and virtual networks**, add your **current IP address** to the list of populated IP addresses and select **Save**
   ![image](https://user-images.githubusercontent.com/472320/129544102-d6d5e109-4dec-4a8e-9a26-947a75d525d4.png)

   > It may take 10-15 minutes for the changes to take effect

5. Once saved, under **Data Explorer**, drill down in to **appConfig** container and select item `0`. You should see some configuration
   ![image](https://user-images.githubusercontent.com/472320/129545068-c813538e-ca27-4f8d-865b-bd769672c3f6.png)


# Change Configuration
Now you have access to **appConfig** item `0`, you can make changes. Now might be a good idea to copy the value and keep just in case. It is in JSON format and can be saved with a .json file extension.

## Configure "Allow guests"
1. Change **teamAllowGuestsDefault** to `true` to have "Allow guests" checked by default, otherwise set to `false`
2. Update the document on the top menu

## Configure "Team visibility"
1. Change **teamVisbilityDefault** to `public` or `private` to set the default checked value under "Team visibility"
2. Update the document on the top menu

## Configure "Minimum Team owners"
1. Change **minimumTeamOwners** to the minimum number of Teams owners for each Team. It cannot be less than `1`
2. Update the document on the top menu

## Configure Teams templates
1. Go to [Teams Admin Center](https://admin.teams.microsoft.com) and under **Teams**>**Team templates** create or choose a Team template you would like to use
   > If you are creating a new template, there is a [known issue](https://github.com/leeford/team-request-app/wiki/Known-issues#non-us-locale-team-templates) with templates that are *not* set to English (United States)
2. Take a note of the `Name`, `Template ID` and `Short description` of the template
   ![image](https://user-images.githubusercontent.com/472320/129546687-d5e99ee6-9277-43c5-800b-d7a79ac25253.png)

3. Back in Cosmos, add a new **object** under the **teamTemplates** array in the following format with the values of your template
   ```json
    {
        "id": "<Template ID>",
        "displayName": "<Name>",
        "shortDescription": "<Short description>"
    }
   ```
   ![image](https://user-images.githubusercontent.com/472320/129547151-73c41a26-c4b0-4ab5-9c44-37c106c82ec7.png)
4. Update the document on the top menu