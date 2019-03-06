# [APIClient](ModIO.APIClient).SubmitReport

public static void SubmitReport([SubmitReportParameters](ModIO.API.SubmitReportParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | Report data to submit |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a report against a mod/resource on mod.io.

**NOTE:** Reports can also be [submitted online](https://mod.io/report/widget). Additionally, the [mod.io terms of use](https://mod.io/terms/widget) contain details on which content is and isn't acceptable.

See also: [docs.mod.io page](https://docs.mod.io/#submit-report)

