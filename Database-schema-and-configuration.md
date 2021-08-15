The solution is comprised of two containers within Cosmos DB:

* appConfig
* teamRequests

# appConfig
This container contains all configuration parameters for the app in the following schema:

```json
{
    "id": "0",
    "teamAllowGuestsDefault": false,
    "teamVisbilityDefault": "private",
    "minimumTeamOwners": 2,
    "teamTemplates": [
        {
            "id": "standard",
            "displayName": "Standard",
            "shortDescription": "Standard Team"
        }
    ]
}
```
| Property                 | Type    | Description                                                                                                                                                                                                                                                                 |
| ------------------------ | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                     | string  | Hardcoded as `0`. Should not be changed                                                                                                                                                                                                                                     |
| `teamAllowGuestsDefault` | boolean | Default value in app for "Allow guests"                                                                                                                                                                                                                                     |
| `teamVisbilityDefault`   | string  | Default value in app for "Team visibility". Valid values are `private` or `public`                                                                                                                                                                                          |
| `minimumTeamOwners`      | int     | Minimum number of required owners of a Team                                                                                                                                                                                                                                 |
| `teamTemplates`          | array   | List of Teams templates (created in Teams Admin Center). Each template object should contain the following values: `id` - ID of Teams template, `displayName` - Name of Teams template in dropdown, `shortDescription` - Description of Teams template in dropdown. Must have atleast one template |

# teamRequests
This container contains all Team requests by users. Each item uses the following schema:

```json
{
    "id": "13fee18e-bfd4-4fd7-a5a7-765c049b9afd",
    "requestedDateTime": "2021-08-11T12:55:09.553Z",
    "requestedByUserId": "f4304898-e142-42b2-8c9f-8363973da0e7",
    "requestStatus": "Complete",
    "requestStatusHistory": [
        {
            "status": "Requested",
            "statusDateTime": "2021-08-11T12:55:09.554Z"
        },
        {
            "status": "Creating",
            "statusDateTime": "2021-08-11T12:55:09.805Z"
        },
        {
            "status": "Complete",
            "statusDateTime": "2021-08-11T12:55:39.662Z"
        }
    ],
    "teamAllowGuests": true,
    "teamDescription": "Test team",
    "teamDisplayName": "GRP-Testing",
    "teamMembers": [
        "https://graph.microsoft.com/v1.0/users('f89d7b7c-64da-4276-be22-9e7c50e16967')"
    ],
    "teamOwners": [
        "https://graph.microsoft.com/v1.0/users('f4304898-e142-42b2-8c9f-8363973da0e7')",
        "https://graph.microsoft.com/v1.0/users('f8a76fcc-a586-4bfd-bb16-31929d77db84')"
    ],
    "teamTemplate": {
        "id": "standard",
        "displayName": "Standard",
        "shortDescription": "Standard Team"
    },
    "teamVisibility": "private",
    "graphRequests": [
        {
            "uri": "/teams",
            "body": {
                "template@odata.bind": "https://graph.microsoft.com/v1.0/teamsTemplates('standard')",
                "description": "Test team",
                "displayName": "GRP-Testing",
                "members": [
                    {
                        "@odata.type": "#microsoft.graph.aadUserConversationMember",
                        "roles": [
                            "owner"
                        ],
                        "user@odata.bind": "https://graph.microsoft.com/v1.0/users('f4304898-e142-42b2-8c9f-8363973da0e7')"
                    }
                ],
                "visibility": "private"
            }
        },
        {
            "uri": "/teams/fb26e4f9-dc82-49a0-8ef5-41fd037c2cf0/members",
            "body": {
                "@odata.type": "#microsoft.graph.aadUserConversationMember",
                "roles": [
                    "member"
                ],
                "user@odata.bind": "https://graph.microsoft.com/v1.0/users('f89d7b7c-64da-4276-be22-9e7c50e16967')"
            }
        },
        {
            "uri": "/teams/fb26e4f9-dc82-49a0-8ef5-41fd037c2cf0/owners",
            "body": {
                "@odata.type": "#microsoft.graph.aadUserConversationMember",
                "roles": [
                    "owner"
                ],
                "user@odata.bind": "https://graph.microsoft.com/v1.0/users('f4304898-e142-42b2-8c9f-8363973da0e7')"
            }
        },
        {
            "uri": "/teams/fb26e4f9-dc82-49a0-8ef5-41fd037c2cf0/owners",
            "body": {
                "@odata.type": "#microsoft.graph.aadUserConversationMember",
                "roles": [
                    "owner"
                ],
                "user@odata.bind": "https://graph.microsoft.com/v1.0/users('f8a76fcc-a586-4bfd-bb16-31929d77db84')"
            }
        }
    ],
    "createdTeamId": "fb26e4f9-dc82-49a0-8ef5-41fd037c2cf0"
}
```

| Property | Type | Description |
| -------- | ---- | ----------- |
| `id` | string | Unique identifier of request |
| `requestedDateTime` | string | Date and time the request was made |
| `requestedByUserId` | string | ID of user who made the request |
| `requestStatus` | string | Current status of the request |
| `requestStatusHistory` | array | History of the request from request to current status |
| `teamAllowGuests` | boolean | Does the Team allow guests |
| `teamDescription` | string | Team description |
| `teamDisplayName` | string | Team name |
| `teamMembers` | array | List of members of the Team, referenced by their ID in MS Graph |
| `teamOwners` | array | List of owners of the Team, referenced by their ID in MS Graph |
| `teamTemplate` | object | Template used to create Team with |
| `teamVisibility` | string | Visibility of the Team |
| `graphRequests` | array | List of requests sent to MS Graph |
| `createdTeamId` | string | ID of created Team (if successful)
