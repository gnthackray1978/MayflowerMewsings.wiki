**todo currently this is all a bit of a hack and needs tidying up*

### idsReducers.jsx

A new server params object needs adding, to represent the new client on its domain. e.g.

`  IdServParams :{`  
    `authority: "https://msgauth01.azurewebsites.net",`  
    `redirect_uri: "http://localhost:1234",`  
    `post_logout_redirect_uri: "http://localhost:1234",`  
    `silent_redirect_uri: 'http://localhost:1234/redirect',`  
    `google_token_uri :'https://msgauth01.azurewebsites.net/token'`  
  `},`  

### IDSConnect.jsx

some code needs adding into the mapStateToProps function to switch between the different params objects dependent on what the domain is. e.g.

`  let config = state.ids.IdServParams;`

  `if(window.location.origin.includes('gnthackray'))`
    `config = state.ids.GNTServParams;   `

  `return {`
    `config : config,`



