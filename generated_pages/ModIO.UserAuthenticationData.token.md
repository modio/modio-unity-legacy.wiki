# [UserAuthenticationData](ModIO.UserAuthenticationData).token

public string token;

## Description

User authentication token to send with API requests identifying the user.

This value uniquely identifies the user and their access rights for a specific game or app, and allows the authentication of the user's credentials in update/submission requests to the mod.io servers and query the authenticated user's details.

See [Authentication and Security](Authentication-And-Security#user-authentication) for more information.

See also: [[ModIO.APIClient.SendSecurityCode]], [[ModIO.APIClient.GetOAuthToken]]

