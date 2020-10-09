## Introduction

SIGA provides REST based interface for creating and signing ASIC-E based containers (this includes BDOC). Following use cases (given for hashcode enpoints) give overview of steps needed to sign a document.
The flows show the sequence of needed steps, please check API description for exact parameters for each request/response.

The service provides its API description in [WADL form](https://github.com/open-eid/SiGa/blob/develop/siga-webapp/src/main/resources/static/siga.wadl) and in [human readable form](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description) 

## Create hashcode container and sign with Mobile-ID

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Create_and_sign_MID.png) 

## Upload signed hashcode container and sign externally (with ID card)

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Upload_and_sign_externally.png) 

## Create hashcode container and sign with Smart-ID

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/create_and_sign_SID.png) 

## Create hashcode container and sign with Smart-ID with known document number.

This case is only possible if Smart-ID documentNumber is previously known for the integrating service. For example there has been authentication with Smart-ID before signing and documentNumber has been stored for later use in signing.

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/create_and_sign_SID_short.png) 

## Validate hashcode container
1) Validate created container in session
2) Validate uploaded container in session 
3) Validate container without a session

![](https://github.com/open-eid/SiGa/blob/develop/docs/img/Validation.png) 