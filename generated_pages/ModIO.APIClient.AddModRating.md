# [APIClient](ModIO.APIClient).AddModRating

public static void AddModRating(int modId, [AddModRatingParameters](ModIO.API.AddModRatingParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Submit a positive or negative rating for a mod. Each user can supply only one rating for a mod, subsequent ratings will override the old value. Successful request will return an [[ModIO.APIMessage]].

You can order mods by their rating, and view their rating in the [[ModIO.ModProfile]].

