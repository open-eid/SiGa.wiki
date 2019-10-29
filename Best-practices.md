## Introduction

Interfacing with SiGA is easy. Yet, the operations should be carefully planned and executed.
Therefore this document describes best practices for using SiGa. 

## Security

* Web applications, that enable digital signing using Mobile-ID or ID-card, should use encrypted channel (HTTPS) between browser and web server.
* Web application trusts SiGa. It means that application has truststore, which contains SiGa web server certificate.
* Sensitive information must be kept secret. For example, SiGa signing secret key. 

## Prevent spamming

It is mandatory for application providers to prevent spamming. 

The response of [Request Mobile-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-mobile-id-signing-status) will be returned immediately and the Application provider has to repeat the request after some time.
It is recommended that polling delay between Mobile-ID status requests are 2-10 seconds.

## Showing verification code to end-user

Application, that enables users to digitally sign documents using Mobile-ID, must clearly present verification code to the user and warn the user to check if challenge number presented by application is the same as challenge number on mobile phone screen.
If challenge numbers differ, Mobile-ID operation has to be cancelled. Challenge number should be correctly implemented and highly visible also when Mobile-ID operations are used from Mobile device browser.
Verification code can be found from Start Mobile-ID signing response under challengeId: [Start Mobile-ID response](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#response-parameters-7).

## Signature validation

It is recommended to validate the signature after signature creation. For that, use endpoint : [Get validation report](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-validation-of-hashcode-container-in-session). 
Each signature must be validated. Signature indication value must be "TOTAL-PASSED". Otherwise, the signature is not valid.

## Handling error codes

For most cases, it is not needed to show end-user mapped SiGa error codes, but for some cases it is necessary.

Handling Mobile-ID responses: 
* [Start Mobile-ID signing](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#start-mobile-id-signing): It is recommended to present a suitable error message to the user when error code is MID_EXCEPTION and error message is NOT_FOUND or NOT_ACTIVE_FAULT.
* [Request Mobile-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-mobile-id-signing-status): It is recommended to present a suitable error message to the user when midStatus is not expected result.

## Container deletion

It is recommended to delete container from session after not using that container anymore. For that, use endpoint: [Delete hashcode container](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#delete-hashcode-container).
