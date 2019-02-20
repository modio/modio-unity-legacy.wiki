# WebRequestError

class in ModIO


## Properties
| Name | Description |
| - | - |
| [message](ModIO.WebRequestError.message) | The server response to your request. Responses will vary depending on the endpoint, but the object structure will persist. |
| [fieldValidationMessages](ModIO.WebRequestError.fieldValidationMessages) | Optional Validation errors object. This field is only supplied if the response is a validation error 422 Unprocessible Entity. |
| [method](ModIO.WebRequestError.method) |  |
| [url](ModIO.WebRequestError.url) |  |
| [timeStamp](ModIO.WebRequestError.timeStamp) |  |
| [responseCode](ModIO.WebRequestError.responseCode) |  |
| [processingException](ModIO.WebRequestError.processingException) |  |
| [responseHeaders](ModIO.WebRequestError.responseHeaders) |  |
| [responseBody](ModIO.WebRequestError.responseBody) |  |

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
