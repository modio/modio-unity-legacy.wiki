# [APIClient](ModIO.APIClient).GetAllModfiles

public static void GetAllModfiles(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[Modfile](ModIO.Modfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all files that are published for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommended reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want.

If the game requires mod downloads to be initiated via the API, the [[ModIO.ModfileLocator.binaryURL]] returned will contain a verification hash. This hash must be supplied to get the modfile, and will expire at the time contained in [[ModIO.ModfileLocator.dateExpires]]. Saving and reusing the [[ModIO.ModfileLocator.binaryURL]] won't work in this situation given its dynamic nature.

