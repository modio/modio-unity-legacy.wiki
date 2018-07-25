# [AddModKVPMetadataParameters](ModIO.API.AddModKVPMetadataParameters).metadata

public string[] metadata { public set; }

## Description

[REQUIRED] Array containing one or more key value pairs where the the key and value are separated by a colon ':' (if the string contains multiple colons the split will occur on the first matched, i.e. pistol-dmg:800:400 will become key: pistol-dmg, value: 800:400).

- Keys support alphanumeric, '_' and '-' characters only.
- Keys can map to multiple values (1-to-many relationship).
- Keys and values cannot exceed 255 characters in length.
- Key value pairs are searchable by exact match only.

