# kong-oas-updater


## Purpose
This repo demonstrates updating OAS files in the Kong Konnect Developer Portal using Kong Konnect APIs.  It is optional to then set the updated OAS file as "current" in the developer portal. 

## How it works

### Prerequisites 
* Kong Konnect account with correct role and permissions
* Kong Konnect PAT
* Published OAS file in the Kong Konnect Developer portal and knowledge of the OAS's Id

###   
The GitHub action is set up so that any push to the repo's main branch will execute the action. The action can also be run from the UI.  The action fetches the SpacecCraft.json file from the specification file and uses it as part of the POST to `https://$REGION.api.konghq.com/v3/apis/$API_ID/versions`. A PATCH request is sent to the `https://$REGION.api.konghq.com/v3/apis/$API_ID` to make the updated specification current.
