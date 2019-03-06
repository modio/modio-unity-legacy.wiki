# UserAuthenticationData

struct in ModIO

## Description

A singleton struct that is referenced by multiple classes for user authentication.

## Constant Properties
| Name | Description |
| - | - |
| [NONE](ModIO.UserAuthenticationData.NONE) | An instance of UserAuthenticationData with zeroed fields. |
| [FILE_LOCATION](ModIO.UserAuthenticationData.FILE_LOCATION) | Location of the settings file. |

## Static Properties
| Name | Description |
| - | - |
| [instance](ModIO.UserAuthenticationData.instance) | Singleton instance to be used as the current/active data. |

## Properties
| Name | Description |
| - | - |
| [userId](ModIO.UserAuthenticationData.userId) | User Id associated with the stored OAuthToken. |
| [token](ModIO.UserAuthenticationData.token) | User authentication token to send with API requests identifying the user. |

## Static Methods
| Name | Description |
| - | - |
| [Clear](ModIO.UserAuthenticationData.Clear) | Clears the instance and deletes the data on disk. |
