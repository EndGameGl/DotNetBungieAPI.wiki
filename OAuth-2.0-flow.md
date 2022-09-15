# Summary

To perform OAuth 2.0 flow with this library you must do the following:
- `var authState = IBungieClient.Authorization.CreateNewAuthenticationAwaiter()` - Get auth state to perform auth with
- `var link = IBungieClient.Authorization.GetAuthorizationLink(authState);` - Get link that user will be challenged with
- redirect user to generated link
- obtain `code` and `state` from auth callback (via api controller or just copy them from uri, any will do)
- `authState.ReceiveCode(code, state);` - Validate code and state with authState instance you had (you can store them in any way you want, for example as `Dictionary<string, AuthorizationState>` where string is state generated)
- `var tokenData = await IBungieClient.Authorization.GetAuthTokenAsync(authState);` Retrieve token and use that for any required operations
- `IBungieClient.Authorization.RenewToken(tokenData);` Token can be renewed here