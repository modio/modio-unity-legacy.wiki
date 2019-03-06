# WebRequestError

class in ModIO


## Properties
| Name | Description |
| - | - |
| [webRequest](ModIO.WebRequestError.webRequest) | UnityWebRequest that generated the data for the error. |
| [timeStamp](ModIO.WebRequestError.timeStamp) | The ServerTimeStamp at which the request was received. |
| [errorMessage](ModIO.WebRequestError.errorMessage) | The message returned by the API explaining the error. |
| [fieldValidationMessages](ModIO.WebRequestError.fieldValidationMessages) | Errors pertaining to specific POST data fields. |
| [isAuthenticationInvalid](ModIO.WebRequestError.isAuthenticationInvalid) | Indicates whether the provided authentication data was rejected. |
| [isServerUnreachable](ModIO.WebRequestError.isServerUnreachable) | Indicates whether the mod.io servers a unreachable (for whatever reason). |
| [isRequestUnresolvable](ModIO.WebRequestError.isRequestUnresolvable) | Indicates whether this request will always fail for the provided data. |
| [limitedUntilTimeStamp](ModIO.WebRequestError.limitedUntilTimeStamp) | Indicates whether the request triggered the Rate Limiter and when to retry. |
| [displayMessage](ModIO.WebRequestError.displayMessage) | A player/user-friendly message to display on the UI. |
| [responseCode](ModIO.WebRequestError.responseCode) |  |
| [method](ModIO.WebRequestError.method) |  |
| [url](ModIO.WebRequestError.url) |  |
| [responseHeaders](ModIO.WebRequestError.responseHeaders) |  |
| [responseBody](ModIO.WebRequestError.responseBody) |  |
| [message](ModIO.WebRequestError.message) | [Obsolete] The message returned by the API explaining the error. |

## Static Methods
| Name | Description |
| - | - |
| [GenerateFromWebRequest](ModIO.WebRequestError.GenerateFromWebRequest) |  |
| [GenerateLocal](ModIO.WebRequestError.GenerateLocal) |  |
| [LogAsWarning](ModIO.WebRequestError.LogAsWarning) |  |

## Public Methods
| Name | Description |
| - | - |
| [ToUnityDebugString](ModIO.WebRequestError.ToUnityDebugString) |  |
