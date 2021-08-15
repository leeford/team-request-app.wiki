![image](https://user-images.githubusercontent.com/472320/129100876-9310fc96-4ca8-4221-9408-48a6c3c602fd.png)

The solution is fully hosted within an Azure tenant. It comprises of the following components:

# Web App
This is where the app runs from. The Web App is accessed directly from Teams.

# Cosmos DB
Cosmos DB is the data store for the Web App. It stores configuration and Team requests. As a security measure, the Cosmos DB account is configured to only allow access from the Web App's IP addresses.

# Key Vault
A Key Vault is used to store all sensitive information such as connection strings to Cosmos DB. The Web is granted access to the Key Vault using Managed Identity. As an additional security measure, the Key Vault is configured to only allow access from the Web App's IP addresses.

# Managed Identity
A system-assigned Managed Identity is assigned to the Web App. This is granted permissions to access the Key Vault and Microsoft Graph on behalf the Web App.

# Azure AD App Registration
An Azure AD App Registration is used to provide the signed-in user of Teams access to the app (using SSO) without having to sign-in.

# Application Insights
Application Insights is used to collect telemetry from the Web App, such as requests, performance, failures etc. This is useful for troubleshooting.

# Microsoft Graph
Microsoft Graph API is used to access resources within the organisation. In this solution, we are retrieving user details (name, job title) and existing Teams. Microsoft Graph API is also used to validate the Team name and in the Team creation process.
