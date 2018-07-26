# AddModKVPMetadataParameters

class in ModIO.API

inherits from: [RequestParameters](ModIO.API.RequestParameters)


## Properties
| Name | Description |
| - | - |
| [metadata](ModIO.API.AddModKVPMetadataParameters.metadata) | [REQUIRED] Array containing one or more key value pairs where the the key and value are separated by a colon ':' (if the string contains multiple colons the split will occur on the first matched, i.e. pistol-dmg:800:400 will become key: pistol-dmg, value: 800:400). |
| [binaryData](ModIO.API.RequestParameters.binaryData) |  |
| [stringValues](ModIO.API.RequestParameters.stringValues) |  |

## Static Methods
| Name | Description |
| - | - |
| [ConvertMetadataKVPsToAPIStrings](ModIO.API.AddModKVPMetadataParameters.ConvertMetadataKVPsToAPIStrings) | Takes an array of [[ModIO.MetadataKVP]] and produces an array of API recognized strings to be assigned to [[ModIO.AddModKVPMetadataParameters.metadata]] |

## Public Methods
| Name | Description |
| - | - |
| [SetBinaryData](ModIO.API.RequestParameters.SetBinaryData) |  |
| [SetStringArrayValue\<T>](ModIO.API.RequestParameters.SetStringArrayValue[T]) |  |
| [SetStringValue\<T>](ModIO.API.RequestParameters.SetStringValue[T]) |  |
