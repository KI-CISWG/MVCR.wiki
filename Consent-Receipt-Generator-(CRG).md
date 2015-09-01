# Consent Receipt Generator (CRG)
The github GitHub repository for this code is --> https://github.com/bspk/cr_web
1.	for API Documentation and examples, these can be found at http://api.consentreceipt.org/doc/
Consent Receipt Generator API

This server provides a consent receipt generation API. The API consists of a single endpoint:
http://www.consentreceipt.org/mvcr/api

This endpoint accepts HTTP POST requests with input in the form of JSON (application/json) documents and output in the form of a signed JSON Web Token (application/jwt).
How It Works
The API takes in a JSON document describing the consent transaction for which the receipt is to be generated. This object includes artifactsartefacts such as the presiding jurisdiction for the consent action, an identifier for the party consenting. The output of the API is a signed JSON Web Token (JWT) whose payload consists of all of the input data as well as several additional fields. This JWT is digitally signed by the server.
Digital Signature Information
The output JWT is signed using the RS256 algorithm defined in JSON Web Signatures. The server's public key is published in JSON Web Key format at:
http://www.consentreceipt.org/api
Example
An example input to the API is the following JSON object:
The latest documentation for example input can be found at http://www.consentreceipt.org/api (Note: At the moment 1-Aug-2015 It is out of sync with this v0.7 of the specification, when it is in sync it should be pasted here)
