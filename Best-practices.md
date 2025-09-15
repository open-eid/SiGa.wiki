## Introduction

This document describes some practices for web applications integrating with SiGa service.
## Examples
Take a look at the [sample application](https://github.com/open-eid/SiGa-demo-application) code for Java implementation examples. You can get examples of request and response JSONs as well if you run the sample application and sign with ID card or Mobile-ID. Sample application and SiGa service can be started [using docker.](https://github.com/open-eid/SiGa#running-siga-with-docker)

## Testing

Digital Signature Gateway service

It is only possible to test with TEST certificates if digidoc4jTest profile is active (The profile is active in Docker container by default). 
This includes ID-Cards, Mobile-ID, e-Seals, Smart-ID. More info on different testing options can be found [here](https://www.id.ee/en/article/service-testing-general-information/).

### Special considerations for testing

* **Timeouts** - Signing can take time depending on signing method, the number of files in the container, etc.
  All signing methods (ID-card, Mobile-ID, Smart-ID, etc.) must be tested with proper timeout handling.
  The integrating application must ensure that users receive clear feedback during longer signing processes and cannot trigger multiple parallel signing actions on one signing process.
* **Authorization** - Be sure to check that correct [URL encoding rules](https://github.com/open-eid/SiGa/wiki/Authorization#url-encoding-rules) and charset encoding are used. Verify that different [HMAC algorithms](https://github.com/open-eid/SiGa/wiki/Authorization#headers) are supported.
* **Mobile-ID signing** - Ensure that challengeID/verification code is correctly shown to customer.
  Test the negative cases ([Mobile-ID testnumbers can be found here](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)) and ensure that user is given correct feedback.
* **Signing with ID card** - Test insertion of card in different steps of the signing flow (before clicking sign, after clicking sign...).
* **Validation result** - Test both valid and invalid containers to ensure that correct result is shown for user.

## Authorization

* Be sure that server clock is correctly synchronized. SiGa has the expiration time for timestamps and too big clock skew can result on invalid authorization.
* Calculate new signature for every request, even if you resend the same request again.
* Take care that "X-Authorization-..." headers are not removed by firewall/proxy/... or that no additional data are inserted into the request body after signature calculation.

## Security

* Web applications, that enable digital signing using Mobile-ID or ID-card, should use encrypted channel (HTTPS) between browser and web server.
* Web application should trusts SiGa service TSL certificate. It means that web application should use truststore, which contains SiGa service certificate.
* Sensitive information must be handled with care. For example, SiGa signing secret key, truststore passwords etc must be kept secret.
* If your integrating system manipulates containers (which it has to do when using hashcode enpoints) make sure the system is protected from zip related attacks (for example zip bombs). 

## Remote signing: usage of dataToSign and digestAlgorithm

* SiGa returns dataToSign XML structure in Base64. This structure needs to be signed using some sort of signing device. How the signing is actually done depends on the device. For example [Web eID](https://github.com/web-eid/web-eid.js) needs the hash to be signed, not the structure itself. Therefore, the structure needs to be hashed before passing it web-eid.js.
* SiGa returns digestAlgorithm, that was used to prepare the dataToSign. This algo must be used on creating the signature. Keep in mind that for your implementation you may need to convert the hash algo name. For Web eID, you need to convert from SHA512 to SHA-512.
* Do not hardcode the digestAlgorithm on your side. Currently SiGa uses SHA512 exclusively, but the algo may change in future.
* Take care that users can not activate signing several times in one signing process (for example click on sign button several times).

## Mobile-ID: Prevent spamming

Web service **MUST** poll [Mobile-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-mobile-id-signing-status) **with a delay between each request**. 
The recommended polling delay between Mobile-ID status requests is 2-10 seconds. 

## Mobile-ID: Showing verification code to end-user

Applications that enable users to digitally sign documents using Mobile-ID must clearly present verification code to the user and warn the user to check if challenge number presented by application is the same as challenge number on mobile phone screen.
If challenge numbers differ, Mobile-ID operation has to be cancelled by the user. Challenge number should be correctly implemented and highly visible also when using mobile devices.
Verification code can be found from Start Mobile-ID signing response under challengeId: [Start Mobile-ID response](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#response-parameters-7).

## Smart-ID: Prevent spamming

Web service **MUST** poll [Smart-ID certificate selection status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-certificate-selection-status) and  [Smart-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-smart-id-signing-status)**with a delay between each request**. 
The recommended polling delay between Smart-ID status requests is 2-10 seconds. 

## Smart-ID: Showing verification code to end-user

Applications that enable users to digitally sign documents using Smart-ID must clearly present verification code to the user and warn the user to check if challenge number presented by application is the same as challenge number on mobile phone screen.
If challenge numbers differ, Smart-ID operation has to be cancelled by the user. Challenge number should be correctly implemented and highly visible also when using mobile device.
Verification code can be found from [Start Smart-ID response](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#response-parameters-11) in challangeId field.

Starting from SiGa release 2.5.0, it is possible to opt for a more secure verification code practice where a signer has to choose the correct verification code from possible 3 choices. Please refer to [siga.sid.interaction-type](https://github.com/open-eid/SiGa/blob/master/README.md#siga-smart-id-configuration).


## Signature validation

It is recommended to validate the signature after signature creation for extra confirmation. For that, use endpoint : [Get validation report](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-validation-of-hashcode-container-in-session). 
validSignaturesCount must match the signaturesCount value. For determining the status of each signers signature, signatures indication value can be checked. Signature is valid when the indication is TOTAL-PASSED.

## Handling error codes

For most cases, it is not needed to show specific error codes from SiGa to end users, these cases can be handled by web applications internally. However, Mobile-ID and Smart-ID requires interaction with user and it is needed to present a suitable information to user.

Handling Mobile-ID responses: 
* [Start Mobile-ID signing](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#start-mobile-id-signing): It is recommended to present a suitable error message to the user when error code is MID_EXCEPTION and error message is NOT_FOUND. This error is returned when phone number and id code combination do not return any Mobile-ID user. This can be due mistake on inputting the values or the certificates have been suspended/revoked.
* [Request Mobile-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-mobile-id-signing-status): It is recommended to present a suitable error message to the user when midStatus is not SIGNATURE.

Handling Smart-ID responses: 
* [Request Smart-ID certificate selection status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-certificate-selection-status): It is recommended to present a suitable error message to the user when error code is SMARTID_EXCEPTION and error message is NOT_FOUND. This can be due mistake on inputting the personal identification code, user do not have Smart-ID account or the certificates have been suspended/revoked. 
It is recommended to present a suitable error message to the user when sidStatus is not CERTIFICATE.
* [Request Smart-ID signing status](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#request-smart-id-signing-status): It is recommended to present a suitable error message to the user when sidStatus is not SIGNATURE.


## Container deletion

It is recommended to delete container from session after finishing the required actions. This prevents reaching the maximum connection limits. For that, use endpoint: [Delete hashcode container](https://github.com/open-eid/SiGa/wiki/Hashcode-API-description#delete-hashcode-container).
