# [APIClient](ModIO.APIClient).RequestSteamAuthentication

public static void RequestSteamAuthentication(string steamUserAuthenticationTicket, Action\<string> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| steamUserAuthenticationTicket | The Steam users (Encrypted App Ticket)[[https://partner.steamgames.com/doc/features/auth#encryptedapptickets](https://partner.steamgames.com/doc/features/auth#encryptedapptickets)] provided by the Steamworks SDK. |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Request an OAuthToken using a Steam User authentication ticket.

This request can be used to request a user authentication token for the game/app instead sending the user an email with [[ModIO.APIClient.SendSecurityCode]].

See [Authentication and Security](Authentication-And-Security#game-profile-api-key-and-id) for more information.

See also: [docs.mod.io page](https://docs.mod.io/#authenticate-via-steam), [[ModIO.APIClient.GetOAuthToken]], [[ModIO.UserAuthenticationData]]

