# Skeleton React App

## **Client URL Settings that need changing**
\
\
\
**KeyVault**

TestClientURL
\
\
\
**AzureDB**

   _*only use domain and port part of the url_

   _e.g. http://localhost:1234 NOT http://localhost:1234/token_


ClientCorsOrigins.Origin 

ClientPostLogoutRedirectUris.PostLogoutRedirectUri

ClientRedirectUris.RedirectUri
\
\
\
**idsReducers.jsx in react app**

  IdServParams :{

    authority: "https://msgauth01.azurewebsites.net",

    redirect_uri: "http://localhost:1234",

    post_logout_redirect_uri: "http://localhost:1234",

    silent_redirect_uri: 'http://localhost:1234/redirect',

    google_token_uri :'https://msgauth01.azurewebsites.net/token'
  },


