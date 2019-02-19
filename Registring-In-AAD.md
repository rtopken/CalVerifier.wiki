In order to use the tool - you might have to register it in AAD. Use this article to help:

[https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal)

The tool will read the ClientID in from the CalVerifier.exe.config file that is included with the app.  You should be able to replace the ClientID with the ID from the registration (Application ID number, not Object ID number), and that should get things working.

Here is an example of the config file:

`<?xml version="1.0" encoding="utf-8" ?>`

`<configuration>`

    `<startup> `

        `<supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6.1" />`

    `</startup>`

  `<appSettings>`

    `<add key="ClientId" value="99ae2651-4245-4951-b37f-5369252e3f57"/>      <<<<<<< This line...`

  `</appSettings>`

`</configuration>`


Also, if there is an error about the redirect URI please set it to https://CalVerifier.  It’s a native app, but requires this value, and I think the registration in Azure Active Directory needs to match what is in the app.