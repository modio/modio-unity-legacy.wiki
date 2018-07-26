# [APIClient](ModIO.APIClient).GetAllGameTagOptions

public static void GetAllGameTagOptions(Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModTagCategory](ModIO.ModTagCategory)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback |  |
| errorCallback |  |

## Description

Get all tags for the corresponding game, that can be applied to any of its mods. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTagCategory]].

