# Hashcode API description

## Introduction and main use cases

SIGA provides REST based interface for creating and signing ASIC-E based containers (this includes BDOC) in a hashcode form.

The service provides its API description in [WADL form](https://github.com/open-eid/SiGa/blob/develop/siga-webapp/src/main/resources/static/siga.wadl)

### Create hashcode container and sign with MID

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID.png) 

### Upload signed hashcode container and sign externally (with ID card)

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally.png) 

### Validate hashcode container
1) Validate created container in session
2) Validate uploaded container in session 
3) Validate container without a session

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation.png) 


## Authorization

All requests sent to SiGa application must be signed with a previously agreed secret key that is unique to given e-service. The signature is calculated as an HMAC value over the mandatory "Authentication-X-..." headers and the request body contents. For requests that do not contain a payload the body contents are considered as an empty byte array.

Each e-service must be preregistered in the SiGa service. Each e-service is issued a unique service identifier (UUID) and a secret. The secret is shared between the e-service provider and SiGa backend. The secret is encrypted before being stored in service-database. The secret encryption key is stored in Vault and read once on application startup.

In addition to the request payload, the e-service provider must send the following mandatory HTTP headers with every request:

* X-Authorization-Timestamp
* X-Authorization-ServiceUUID
* X-Authorization-Hmac-Algorithm (optional, defaults to "HmacSHA256")
* X-Authorization-Signature

The signature must be calculated before any transformations or compression is applied to the request body.

### Headers

Mandatory headers are same for all API requests. Content-Type may change in case of GET request.

| **Header** | **Mandatory** | **Default value** | **Description** | 
|------------|---------------|-------------------|-----------------|
| X-Authorization-Timestamp | + | - | Timestamp of request generation from client side. UTC timestamp of client system with precision 1 second. |
| X-Authorization-ServiceUUID | + | - |	Unique identifier of the relying party e-service. Used to determine client and e-service making the actual request. |
| X-Authorization-Signature | + | - | Hex encoded value of hmac hash of the canonicalized request data (authentication headers and body contents). |
| X-Authorization-Hmac-Algorithm | - | HmacSHA256 |	Unique identifier of the relying party e-service. Used to determine client and e-service making the actual request. |
| Content-Type | for POST and PUT only | - | The Media type of the body of the request (used with POST and PUT requests). Only supported value is application/json; charset=UTF-8 |

### Signature creation process

1) Given the following example container creation request:

~~~
POST https://siga.ria.ee/v1/hashcodecontainers HTTP/1.1
Accept-Encoding: gzip,deflate
Content-Type: application/json; charset=UTF-8
Content-Length: 370
Host: siga.ria.ee
Connection: Keep-Alive
User-Agent: Example service
X-Authorization-Hmac-Algorithm: HmacSHA256

{
   "containerName": "test.asice",
   "dataFiles":    {
      "fileName": "document.doc",
      "fileHashSha256": "daacfc16653efa09d363d3d0a4a4bd9348add16c11d876465b6a106872dd34d4",
      "fileHashSha512": "4f029e65480e3fc39355267060e63d1059887b3dfce923d06b6ceeffe558c8408f74bd520f0d4593ca8cffb262be2786e195de8334a91faa7dec008cecedcf33",
      "fileSize": "1024"
   }
}
~~~

2) Prepare the current timestamp and ServiceUUID headers for the request:

~~~
X-Authorization-Timestamp: 1551102625
X-Authorization-ServiceUUID: 13d03497-67bf-4879-8382-e8072ea04a09
~~~

3) Prepare the request url and extract the context path with query parameters
Note that the context path string should be extracted after URL Encoring rules are applied:

~~~
urlContextPath = "/hashcodecontainers?someParam=value%20with%20space"
~~~

4) Extract HTTP method name in uppercase

~~~
reqeustMethod = "POST"
~~~

5) Concatenate the values of X-Authorization-ServiceUUID header, X-Authorization-Timestamp header, urlC and requestBody("UTF-8") with the delimiter ':' in the following manner to generate the plaintext for signature calculation:

~~~
plaintext = "13d03497-67bf-4879-8382-e8072ea04a09" + ":" + "1551102625" + ":" + "POST" + ":" + "/hashcodecontainers?someParam=value%20with%20space" + ":" + requestBody("UTF-8")
~~~

6) With the signing secret key, calculcate the HmacSHA256 value for given plaintext

~~~
singingSecret = "112233445566778899"
authSignature = HmacSHA256(plaintext, signigSecret)
~~~

7) Add the signature value to the request header X-Authorization-Signature to constuct the final request

~~~
POST https://siga.ria.ee/v1/hashcodecontainers HTTP/1.1
Accept-Encoding: gzip,deflate
Content-Type: application/json; charset=UTF-8
Content-Length: 370
Host: siga.ria.ee
Connection: Keep-Alive
User-Agent: Example service
X-Authorization-Timestamp: 1551102625
X-Authorization-ServiceUUID: 13d03497-67bf-4879-8382-e8072ea04a09
X-Authorization-Hmac-Algorithm: HmacSHA256
X-Authorization-Signature: 5d57258d493b49bdaf0911e9aa20f5b9c1e25d6a1472779292828fe2ffd0518c

{
   "containerName": "test.asice",
   "dataFiles":    {
      "fileName": "document.doc",
      "fileHashSha256": "daacfc16653efa09d363d3d0a4a4bd9348add16c11d876465b6a106872dd34d4",
      "fileHashSha512": "4f029e65480e3fc39355267060e63d1059887b3dfce923d06b6ceeffe558c8408f74bd520f0d4593ca8cffb262be2786e195de8334a91faa7dec008cecedcf33",
      "fileSize": "1024"
   }
}
~~~

### Url encoding rules

* Do not URL encode any of the unreserved characters that RFC 3986 defines. These unreserved characters are A-Z, a-z, 0-9, hyphen ( - ), underscore ( _ ), period ( . ), and tilde ( ~ ).
* Percent encode extended UTF-8 characters in the form %XY%ZA.
* Percent encode the space character as %20 (and not +, as common encoding schemes do).
* Percent encode all other characters with %XY, where X and Y are hex characters 0-9 and uppercase A-F.

## Hashcode container form

BDOC and ASIC-E container needs to be converted to the hashcode form before sending to the SIGA service. In this form, the data file contents are replaced with their hash values.  
The hahcode form is not standard form, therefor, the containers must not be stored in this way. It is meant for transferring signatures and needed data to the service without the actual data files. 
This gives two benefits, its possible to handle containers with big data files and it conceals the content of the data files from service provider. 
Similarly, when the container is returned by the service, it should be converted back to regular form by inserting back the data file contents. Thus, in the end, the application provider still has a regular container that can be verified by standard tools (i.e., the DigiDoc4 client software). 

### Transforming container to hashcode form

1) Remove all signed files from the container. As the BDOC container is a ZIP-file, this can be accomplished with standard ZIP-file tools. The signed files are in the root folder of the ZIP file.
2) Add hashes of the removed files into the container. Two hash files needs to be added, to the following locations in the container:
* META-INF/hashcodes-sha256.xml
* META-INF/hashcodes-sha512.xml

The first hash file contains the SHA-256 hashes of all of the signed files. Similarly, the second file contains SHA-512 hashes for the same files. 
Both files have the same format: for every signed file, a full path is listed (as it appears in the original container), the hash of the file in Base64, and also the length of the file in bytes. (The XML-schema is below). Hash values are calculated directly on the file contents.

XML-schema for added hashcode files
~~~
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<xs:schema version="1.0" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="hashcodes" type="hashcodesType"/>
  <xs:complexType name="fileEntryType">
    <xs:attribute name="full-path" type="xs:string" use="required"/>
    <xs:attribute name="hash" type="xs:string" use="required"/>
    <xs:attribute name="size" type="xs:long" use="required"/>
  </xs:complexType>
  <xs:complexType name="hashcodesType">
    <xs:sequence>
      <xs:element name="file-entry" type="fileEntryType" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>
~~~

*Notes:*
* The mimetype file should (continue to) be the first file in the ZIP archive.
* The mimetype file should remain not compressed (it should be stored, not for example deflated).

The stucture of hashcode container should look like this:
~~~
├── META-INF
│   ├── **hashcodes-sha256.xml**
│   ├── **hashcodes-sha512.xml**
│   ├── manifest.xml
│   └── signatures0.xml
└── mimetype
~~~

### Transforming hashcode container back to standard form

When the HASHCODE container is returned back by service, analogous steps need to be carried out:

1) The data files need to be added back into the container (the container is in ZIP-format). 

*Notes*

The data files in the container need to have a ZIP-file comment about the BDOC-library. In practice, this comment may simply be copied from other files in the archive (for example, from the „mimetype"-file). Note that the signature files (META-INF/signatureN.xml) should keep their existing comments (this is to preserve information about the tools used for signing particular signatures). An example of such comment is the following:
* LIB DigiDocService/3.6.4 format: BDOC/2.1 Java: 1.7.0_51/Oracle Corporation OS: Windows 8/amd64/6.2 JVM: Java HotSpot(TM) 64-Bit Server VM/Oracle Corporation/24.51-b03

Some care must be taken to prevent accidental alterations to the file structure. Specifically, the ASiC standard mandates the following about the "mimetype" file:

* The "mimetype" file should (continue to) be the first file in the ZIP archive.
* The "mimetype" file should remain not compressed (it should be stored, not for example deflated).

2) Remove all the hash files hashcodes-*.xml from the folder META-INF.

The stucture of hashcode container should look like this:
~~~
├── META-INF
│   ├── manifest.xml
│   └── signatures0.xml
├── **file1.txt**
├── **File2.docx**
└── mimetype
~~~

## Creating container

Method for creating container structure.

| **Method** | **URL** | 
|------------|---------|
| POST | /hashcodecontainers |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| dataFiles | Array | + | Array containing data file objects. |
| dataFiles[0] | Object | + | Object containing data files information. |
| dataFiles[0].fileName | String | + | Name of the data file with full path. |
| dataFiles[0].fileHashSha256 | String | + | SHA256 hash of the data file in Base64. |
| dataFiles[0].fileHashSha512 | String | + | SHA512 hash of the data file in Base64. |
| dataFiles[0].fileSize | Integer | + | size of the file in bytes. |


### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| containerId | String | + | Container ID that is used to identify the container in use. |

## Upload container

Method for uploading hashcode container.

| **Method** | **URL** | 
|------------|---------|
| POST | /upload/hashcodecontainers |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| dataFiles | String | + | Base64 encoded container |


### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| containerId | String | + | Container ID that is used to identify the container in use. |

## Start remote signing

Method for generating data to be signed externally

| **Method** | **URL** | 
|------------|---------|
| POST | /hashcodecontainers/{containerId}/remotesigning |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| signingCertificate | String | + | Base64 encoded container |
| signatureProfile | String | + | Profile of the signature. Available values **LT** - TimeStamp based and **LT_TM** - TimeMark based signatures |
| roles | Array | - | Array of strings describing the signer role |
| signatureProductionPlace | object | - | Base64 encoded container |
| signatureProductionPlace.country | String | - | Signing country |
| signatureProductionPlace.city | String | - | Signing city |
| signatureProductionPlace.stateOrProvince | String | - | Signing state or province |
| signatureProductionPlace.postalCode | String | - | Signing postal code |

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| dataToSign | String | + | Data to be signed on client side |
| digestAlgorithm | String | + | Digest algorithm used to calculate dataToSign. Service uses **SHA512**. |

## Finalize remote signing

Method for returning signature value to service

| **Method** | **URL** | 
|------------|---------|
| PUT | /hashcodecontainers/{containerId}/remotesigning |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| signatureValue | String | + | Externally created signature value |

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| result | String | + | OK is returned |

## Start Mobile-ID signing

Method for starting Mobile-ID signing of container

| **Method** | **URL** | 
|------------|---------|
| POST | /hashcodecontainers/{containerId}/mobileidsigning |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| personIdentifier | String | + | Signers personal national identification code |
| phoneNo | String | + | Signers phone number with **+372** prefix |
| country | String | + | Signers country of origin. ISO 3166-type 2-character country codes are used. Currently only **EE** supported. |
| language | String | + | Language for user dialog in mobile phone. 3-character capitalized acronyms are used. Possible values: **ENG**, **EST**, **RUS**, **LIT**. |
| signatureProfile | String | + | Profile of the signature. Available values **LT** - TimeStamp based and **LT_TM** - TimeMark based signatures |
| roles | Array | - | Array of strings describing the signer role |
| messageToDisplay | String | - | Text displayed in addition to ServiceName and before asking authentication PIN. Maximum length is 40 bytes. In case of Latin letters, this means also a 40 character long text, but Cyrillic characters may be encoded by two bytes and you will not be able to send more than 20 symbols. |
| signatureProductionPlace | object | - | Base64 encoded container |
| signatureProductionPlace.country | String | - | Signing country |
| signatureProductionPlace.city | String | - | Signing city |
| signatureProductionPlace.stateOrProvince | String | - | Signing state or province |
| signatureProductionPlace.postalCode | String | - | Signing postal code |

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| challengeId | String | + | 4-character control code calculated on basis of the Challenge value to be signed. This code is displayed on mobile phone's screen and must be also displayed by integrating web service in order to ensure the user on authencity of the query. |

## Request Mobile-ID signing status

Method for requesting status of the signing process (signer to enter a PIN on the mobile device). This method should be polled with interval while the status is OUTSTANDING_TRANSACTION in all other statuses polling should be stopped.

| **Method** | **URL** | 
|------------|---------|
| GET | /hashcodecontainers/{containerId}/mobileidsigning/status |

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| midStatus | String | + |  <ul><li>SIGNATURE – signature was successfully created;</li><li>OUTSTANDING_TRANSACTION – authentication is still on the way, the status query shall be repeated;</li><li>EXPIRED_TRANSACTION – service timed out before user managed to complete the signing;</li><li>MID_NOT_READY – the Mobile-ID of the SIM is not yet ready for the operations;</li><li>MID_NOT_READY – the Mobile-ID of the SIM is not yet ready for the operations;</li><li>INTERNAL_ERROR – technical error.</li><li>REVOKED_CERTIFICATE – certificate revoked</li><li>NOT_VALID - signature is not valid</li><li>SENDING_ERROR – other error when sending message (phone is incapable of receiving the message, error in messaging server etc.);</li><li>SIM_ERROR – SIM application error;</li><li>PHONE_ABSENT – phone is switched off or out of coverage;</li></ul> |

## Request signature list of given hashcode container

Method for returning all the signers of the container.

| **Method** | **URL** | 
|------------|---------|
| GET | /hashcodecontainers/{containerId}/signatures	|

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| signatures | Array | - | Array of signature objects |
| signatures[0] | Object | + | Object containing signature information  |
| signatures[0].id | String | + | Signature id taken from signature |
| signatures[0].generatedSignatureId | String | + | Unique signature id generated by the service to enable manipulation of signatures.  |
| signatures[0].signerInfo | String | + | Information of signer  |
| signatures[0].signatureProfile | String | + | Signature profile  |

## Request validation of hashcode container in session

Method for retrieving validation report (simple report from SIVA service is returned).

| **Method** | **URL** | 
|------------|---------|
| GET | /hashcodecontainers/{containerId}/validationreport	|

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| validationConclusion | Object | + | Check [SIVA validationConclusion block](http://open-eid.github.io/SiVa/siva2/interfaces/#validation-response-parameters-simple-report-successful-scenario) |

## Request validation of hashcode container without session

Method for validating a hashcode container.

| **Method** | **URL** | 
|------------|---------|
| POST | 	/hashcodecontainers/validationreport |

### Request parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| container | String | + | Base64 encoded container |


### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| validationConclusion | Object | + | Check [SIVA validationConclusion block](http://open-eid.github.io/SiVa/siva2/interfaces/#validation-response-parameters-simple-report-successful-scenario) |

## Request hashcode container

Method for retrieving the container.

| **Method** | **URL** | 
|------------|---------|
| GET | /hashcodecontainers/{containerId}	|

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| container | String | + | Base64 encoded container |

## Delete hashcode container

Method for deleting hashcode container in use.

| **Method** | **URL** | 
|------------|---------|
| DELETE | /hashcodecontainers/{containerId}	|

### Response parameters

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| result | String | + | OK is returned |

## Error responses

| **Parameter** | **Type** | **Mandatory** | **Description** | 
|---------------|----------|---------------|-----------------|
| errorCode | String | + | Error code |
| errorMessage | String | + | Error description  |

