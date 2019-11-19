## Introduction

This document compares SiGa service and DigiDocService (both container and Mobile-ID features). This should give an overview of possible changes needed to migrate.

## Differences in functionality

| **Functionality** | **DigiDocService** | **SiGa** |  **Comment** | 
|-------------------|--------------------|----------|--------------|
| Container creation and manipulation | Yes | Yes |  |
| Support for BDOC and ASICE containers | Yes | Yes | |
| Support for DDOC container | Yes | **No** |  |
| Container hashcode form | Yes | Yes | |
| Signing with external device | Yes | Yes | ID card, e-seal, ... (certificate must be in Estonian TSL). |
| Signing with Mobile-ID | Yes | Yes | SiGa supports Estonian Mobile-ID |
| Authentication with Mobile-ID | Yes | **No** | SiGa is purely signing/container service, use TARA for authentication |
| Verification of certificate validity | Yes | **No** | |
| Signature validation | Yes | Yes |  |



## Differences in protocol

### General differences

| **General differences** | **DigiDocService** | **SiGa** |  **Comment** | 
|-------------------------|--------------------|----------|--------------|
| Protocol | SOAP/XML | REST/JSON |  |
| Hashcode container format | DigiDocService | DigiDocService | Same hahscode container format is used |
| Access to service | IP based | HMAC based authorization | |

### Method differences 
| **DigiDocService** | **SiGa** | **Comment** | 
|--------------------|----------|-------------|
| StartSession | - | "Session" is started in SiGa with upload or creation of container |
| CloseSession | DELETE: /hashcodecontainers/ {containerId} | |
| CreateSignedDoc | POST: /hashcodecontainers | |
| AddDataFile | POST: /hashcodecontainers/ {containerId}/datafiles | | 
| MobileSign | POST: /hashcodecontainers/ {containerId}/mobileidsigning | |
| GetStatusInfo | GET: /hashcodecontainers/ {containerId}/mobileidsigning/ {generatedSignatureId}/status | |
| GetSignedDocInfo | GET: /hashcodecontainers/ {containerId}/validationreport | |
| GetSignedDoc | GET: /hashcodecontainers/ {containerId} | |
| GetDataFile | GET: /hashcodecontainers/ {containerId}/datafiles | Retriever hashcode representation of data files |
| RemoveDataFile | DELETE: /hashcodecontainers/ {containerId}/datafiles/{fileName} | |
| RemoveSignature | - | |
| GetSignersCertificate | - | Available through GET: /hashcodecontainers/ {containerId}/signatures/{signatureId} method |
| GetNotarysCertificate | - | Available through GET: /hashcodecontainers/ {containerId}/signatures/{signatureId} method |
| GetNotary | - | |
| GetVersion | - | |
| PrepareSignature | POST: /hashcodecontainers/ {containerId} /remotesigning | |
| FinalizeSignature | PUT: /hashcodecontainers/ {containerId} /remotesigning/{generatedSignatureId} | |
| MobileCreateSignature | - | |
| GetMobileCreateSignatureStatus | - | |
| GetMobileCertificate | - | |
| MobileSignHash | - | |
| GetMobileSignHashStatusRequest  | - | |
| - | POST: /upload/hashcodecontainers | In DigiDocService this is done with StartSession |
| - | GET: /hashcodecontainers/ {containerId}/signatures | Retrieves signatures list |
| - | GET: /hashcodecontainers/ {containerId} /signatures/{signatureId} | Retrieves information about signature, including used certificates |
| - | POST: /hashcodecontainers/ validationreport | |

## Differences in flows

### Create container and sign with MID 

| **DigiDocService** | **SiGa** |  **Comment** | 
|----------|--------------------|--------------|
| [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID_DDS.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID_DDS.png) | [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID.png) |  |

### Upload container and sign with ID card

| **DigiDocService** | **SiGa** |  **Comment** | 
|----------|--------------------|--------------|
| [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally_DDS.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally_DDS.png) | [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally.png) |  |

## Validate signature 

| **DigiDocService** | **SiGa** |  **Comment** | 
|----------|--------------------|--------------|
| [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation_DDS.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation_DDS.png) | [<img src="https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation.png">](https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation.png) |  |




