# Modfile

class in ModIO


## Constant Properties
| Name | Description |
| - | - |
| [NULL_ID](ModIO.Modfile.NULL_ID) | An id value indicating this profile is not valid. |

## Properties
| Name | Description |
| - | - |
| [id](ModIO.Modfile.id) | Unique modfile id. |
| [modId](ModIO.Modfile.modId) | Unique mod id. |
| [dateAdded](ModIO.Modfile.dateAdded) | Unix timestamp of date file was added. |
| [fileName](ModIO.Modfile.fileName) | Filename including extension. |
| [fileSize](ModIO.Modfile.fileSize) | Size of the file in bytes. |
| [fileHash](ModIO.Modfile.fileHash) | Contains filehash data. |
| [version](ModIO.Modfile.version) | Release version this file represents. |
| [changelog](ModIO.Modfile.changelog) | Changelog for the file. |
| [metadataBlob](ModIO.Modfile.metadataBlob) | Metadata stored by the game developer for this file. |
| [dateScanned](ModIO.Modfile.dateScanned) | Unix timestamp of date file was virus scanned. |
| [virusScanStatus](ModIO.Modfile.virusScanStatus) | Current virus scan status of the file. For newly added files that have yet to be scanned this field will change frequently until a scan is complete |
| [virusScanResult](ModIO.Modfile.virusScanResult) | Was a virus detected: |
| [virusScanHash](ModIO.Modfile.virusScanHash) | VirusTotal proprietary hash to view the scan results. |
| [downloadLocator](ModIO.Modfile.downloadLocator) | Contains download data. |
