# Modfile

class in ModIO

inherits from: [ModfileStub](ModIO.ModfileStub)


## Properties
| Name | Description |
| - | - |
| [dateScanned](ModIO.Modfile.dateScanned) | Unix timestamp of date file was virus scanned. |
| [virusScanStatus](ModIO.Modfile.virusScanStatus) | Current virus scan status of the file. For newly added files that have yet to be scanned this field will change frequently until a scan is complete |
| [virusScanResult](ModIO.Modfile.virusScanResult) | Was a virus detected: |
| [virusScanHash](ModIO.Modfile.virusScanHash) | VirusTotal proprietary hash to view the scan results. |
| [downloadLocator](ModIO.Modfile.downloadLocator) | Contains download data. |
| [changelog](ModIO.ModfileStub.changelog) | Changelog for the file. |
| [dateAdded](ModIO.ModfileStub.dateAdded) | Unix timestamp of date file was added. |
| [fileHash](ModIO.ModfileStub.fileHash) | Contains filehash data. |
| [fileName](ModIO.ModfileStub.fileName) | Filename including extension. |
| [fileSize](ModIO.ModfileStub.fileSize) | Size of the file in bytes. |
| [id](ModIO.ModfileStub.id) | Unique modfile id. |
| [metadataBlob](ModIO.ModfileStub.metadataBlob) | Metadata stored by the game developer for this file. |
| [modId](ModIO.ModfileStub.modId) | Unique mod id. |
| [version](ModIO.ModfileStub.version) | Release version this file represents. |
