
-	[CIS Join Form](https://kantarainitiative.org/signup/?selectedGroup=3)
-	[Consent Receipt Generator](http://api.consentreceipt.org/)
-	[ConsentReceipt.org](http://consentreceipt.org/)



A One Party consent receipt is when the PI Principle, or an auditor, creates his or her own record independently.  
This is represented by Consent Receipt Request Use Case captured CIS Kantara Wiki.   
The consent receipt request form that scrapes the consent transaction to create a record and a requests for the status of the consent is made using the information scraped from the point in time of consent. 
Two Party Use Case
Two Party is generating a consent receipt where there is only the consent receipt provider and receiver.   A two party example for a general website use case can be found here: https://kantarainitiative.org/confluence/x/ToVtB.  This is expected to be the predominant way to provide consent receipts. 
Three  (or Multi-Party) Use Cases
In this context a consent receipt would be provided using a Third Party.  This category of use cases encompasses, third party agent, shared and or delegated data resources/controller use cases. 
There is an active 3rd Party Consent Receipt Generator Demo as a part of developing this version of the specification, which can be found at http://api.consentreceipt.org/
The demo is usable and demonstrates the API which is usable to create a consent 2.0 Alpha Receipt button.  On this page there is a form that uses the API to render and make downloadable as JWT a Consent Receipt in the web page.  
This is an example of a third party issuance of a consent receipt and is required for exploring different legal and liability considerations in consent management. 
To do this we have built a test generator which is an example site that consists of two web pages.  The first for the Consent Receipt Generator (CRG) which is used for providing consent field input and showing the resultant receipt rendering.  The second for documentation.  This is used to help develop implementations and see how the consent receipt (GitHub repository) code is working.
