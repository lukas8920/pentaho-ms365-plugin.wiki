## Application Setup
The first step is to create a new application via 'App registrations => New registration'. Choose your name and be aware that I have not tested Multitenant use cases for this plugin.

![create-application](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/48c88eda-5b4b-44a1-baaa-620c439a83a5)

After registering, the application shows up. The fields marked in red are the inputs for the MS365 Connection step in Pentaho.

![application-overview](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/4aabb985-b305-46e4-94fd-4c5f9a8ce716)

On initial setup of the application, you will need to create a client secret. You can do this by clicking on the link next to client secret in the application overview. You will have to select 'New client secret' and then the secret will be visible in the value field.

![secret-create](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/fa398aa8-c72c-4fc3-af03-27cb379699fb)

For a simple setup, you can now set up an API permission to access sharepoints. All API permissions need to be set up on application level / type. Be aware that the shown Sites.ReadWriteAll (Microsoft API - Microsoft Graph) enables the Pentaho plugin user to access all sharepoints in your organisation (for restrictions please review the next chapter).

![api-permissions](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/7ca26599-36f3-485f-bbc2-5c03d6cef676)

That's it! That's all what's needed for a simple setup which allows you to use the Pentaho plugin.

## Restrict sharepoint access
### Restriction configuration
Without a site restriction, the previously created application will be able to access all sharepoint sites in your organisation. To change this you can change the API permission to Sites.Selected. This will initially block the access to all sharepoints. 

![selected-site-permission](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/f89208e0-faa4-4d55-ab1f-21672a08713d)

Next you need to configure which sharepoints are allowed for the application. For this, you will need to create a new admin application only, which has enhanced rights and can access all sharepoints. Follow the instruction of the previous chapter and set the API permission to Sites.FullControl.All.

![full-read-permission](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/52dcaebc-2887-450e-99db-a4e88a80c809)

You will use the credentials from the just created application to allow the other application to have access to specific sharepoints. Follow the shell script to configure an access.

```
# Replace with your Azure AD tenant details
# Client id of the application which you use for Pentaho 
clientId=[Your clientId]
# Client id which you use to manage access restrictions for other Azure applications
clientAdminId=[Your clientId]
# Client secret of the admin application
clientAdminSecret=[Your client secret]
# Tenant id of the admin application
tenantId=[Your tenant id]
# Site id of the sharepoint which the application for Pentaho is allowed to access
siteId=[Your site id]
# Name of the sharepoint which the application for Pentaho is allowed to access - "SharepointAccessApp" in my case
appName=[Your Pentaho application name]

# Construct the OAuth token endpoint
tokenEndpoint="https://login.microsoftonline.com/${tenantId}/oauth2/v2.0/token"

# Make a POST request to obtain access token
	accessTokenResponse=$(curl -sS -X POST \
  -d "client_id=${clientAdminId}" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "client_secret=${clientAdminSecret}" \
  -d "grant_type=client_credentials" \
  "${tokenEndpoint}")

# Extract access token from the response JSON
accessToken=$(echo "${accessTokenResponse}" | jq -r '.access_token')

# Construct the permission object for the Pentaho application
jsonPayload=$(cat <<EOF 
{ 
  "roles": ["write"], 
  "grantedToIdentities": [{ 
    "application": { 
      "id": "${clientId}", 
      "displayName": "${appName}" 
    } 
  }] 
} 
EOF 
) 

#Construct the permissions endpoint
appRoleAssignmentsEndpoint="https://graph.microsoft.com/v1.0/sites/${siteId}/permissions"

#Make a POST request to set the permission
curl -X POST \
     -H "Authorization: Bearer ${accessToken}" \
     -H "Content-Type: application/json" \
     -d "${jsonPayload}" \
     "${appRoleAssignmentsEndpoint}"
```

And you are done! For testing the access restriction, please jump two chapters ahead. Otherwise, you can continue with the next chapter.

### Sharepoint provider
As soon as you set up an access restriction, you need to tell the Pentaho plugin via Azure which sharepoints are allowed for the Pentaho application.

First set up a new claim, which tells the Pentaho plugin with the token the valid sharepoints - '[Your Sharepoint App] => Overview => Managed Application local directory => Single sign-on'.

![claim-overview](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/5b82c77c-db94-4188-9503-4cb96db523f9)

When creating a claim for Pentaho, the name has to be "sites". In source attribute you can specify a single sharepoint site id (same as the one you allowed with the previous chapter) in the format "id1". Or, you can specify a list of sharepoint site id's in the format "["id1","id2","id3"]".

![claim-edit](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/5ec6c4f8-4c4b-48c7-9987-48cdbfb3aa88)

Next you need to create an endpoint where Pentaho can retrieve the token with the claim. Please create a scope and specify the authorized client application. The scope needs to be in format api://[clientId of application from first chapter]/[any string]. The authorized client application is as well the clientId of the application which you have created in the first chapter.

![api-creation](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/ecc83fe2-7e6d-4c93-bf51-674f752ac4b2)

In the menu 'App roles', please create a new role. Feel free to choose any parameters for this role. Important is that the role has the type application.

![role-creation](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/d94898f7-7a28-4350-bc6b-1b2af5128ee0)

Add the just created role in API permissions - 'Add a permission' => 'APIs my organization uses' => Filter on the name of your application.

![create-permission](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/ed6ef5b8-0bdf-416a-ad77-deb3121cefcf)

Last but not least, please adjust in the Manifest the below two lines if required.

```
"acceptMappedClaims": true
"accessTokenAcceptedVersion": 2
```

![manifest-adjustment](https://github.com/lukas8920/pentaho-ms365-plugin/assets/42778010/d5572e5f-050a-4a3b-b9f7-4c807977f6b0)

## Test routines
### Test permission
In case you have set up the Site.Selected API permission, you can test with the following shell lines whether the permission is active.

```
# Replace with your Azure AD tenant details
# Client id which you use to manage access restrictions for other Azure applications
clientAdminId=[Your clientId]
# Client secret of the admin application
clientAdminSecret=[Your client secret]
# Tenant id of the admin application
tenantId=[Your tenant id]
# Site id of the sharepoint which the application for Pentaho is allowed to access
siteId=[Your site id]

# Construct the OAuth token endpoint
tokenEndpoint="https://login.microsoftonline.com/${tenantId}/oauth2/v2.0/token"

# Make a POST request to obtain access token
	accessTokenResponse=$(curl -sS -X POST \
  -d "client_id=${clientAdminId}" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "client_secret=${clientAdminSecret}" \
  -d "grant_type=client_credentials" \
  "${tokenEndpoint}")

# Extract access token from the response JSON
accessToken=$(echo "${accessTokenResponse}" | jq -r '.access_token')

#Construct the permissions endpoint
appRoleAssignmentsEndpoint="https://graph.microsoft.com/v1.0/sites/${siteId}/permissions"

#Make a GET request to get the permission
curl -X GET \
     -H "Authorization: Bearer ${accessToken}" \
     -H "Content-Type: application/json" \
     "${appRoleAssignmentsEndpoint}"
```

### Test sharepoint access
With the following shell lines you will be able to test whether the access to your sharepoint site is possible and whether other sharepoints are exposed via the application. You should see a successful response, if you followed the previous chapters.

```
# Replace with your Azure AD tenant details
# Client id of the application which you use for Pentaho 
clientId=[Your clientId]
# Client secret of the application which you use for Pentaho
clientSecret=[Your client secret]
# Tenant id of the application
tenantId=[Your tenant id]
# Site id of the sharepoint which the application for Pentaho is allowed to access
siteId=[Your site id]

# Construct the OAuth token endpoint
tokenEndpoint="https://login.microsoftonline.com/${tenantId}/oauth2/v2.0/token"

# Make a POST request to obtain access token
	accessTokenResponse=$(curl -sS -X POST \
  -d "client_id=${clientId}" \
  -d "scope=https://graph.microsoft.com/.default" \
  -d "client_secret=${clientSecret}" \
  -d "grant_type=client_credentials" \
  "${tokenEndpoint}")

# Extract access token from the response JSON
accessToken=$(echo "${accessTokenResponse}" | jq -r '.access_token')

siteEndpoint="https://graph.microsoft.com/v1.0/sites/${siteId}"

#Make a GET request to validate access restriction
curl -X GET \
     -H "Authorization: Bearer ${accessToken}" \
     -H "Content-Type: application/json" \
     "${siteEndpoint}"
```