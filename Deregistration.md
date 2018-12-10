
## Mandatory request parameter(s)
1. RegId
2. RollupId
3. CardSecurityCodeRequested

## Available customization(s)
1. PAN is generated from the Registration Id value by reversing the first six digits and last four digits and keeping the rest of the digits same.
2. Token is generated from the generated PAN by keeping the first six digits and last four digits same and reversing the rest of the digits.
3. ExpirationDate is a constant '0823'.
4. WalletType and ECI value is based on the second to last digit of regId % 4

| Second to Last digit of registration_id % 4 | Payment Method | ECI |
|-----------------------------------|----------------|-----|
| 1 | ANDROID        | 07 |
| 2 | APPLE          | 05  |
| 3 | SAMSUNG        | 07  |


## Example

| Request                                                         | Response                                       |
|-----------------------------------------------------------------|------------------------------------------------|
| RegId: 1234567890123, RollupId: 123, CardSecurityCodeRequested: true| PAN: 6543217893210 ,Token: 6543219873210, CardSecurityCode: 210, ExpirationDate: 0823, WalletType: APPLE, ECI: 07 |

## Sample Request
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id=" ">
            <wsse:Username>abc</wsse:Username>
            <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-profile-1.0#PasswordText"></wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:DeregistrationRequest merchant-ref-id="101">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:RegId>1234567890123456799</urn:RegId>
         <urn:CardSecurityCodeRequested>true</urn:CardSecurityCodeRequested>
      </urn:DeregistrationRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:DeregistrationResponse xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:RequestId>e3f8c8f8-800d-4537-9b90-580d1148b32b</ns2:RequestId>
         <ns2:Token>1234560987543216799</ns2:Token>
         <ns2:PrimaryAccountNumber>6543212109876549976</ns2:PrimaryAccountNumber>
         <ns2:CardSecurityCode>976</ns2:CardSecurityCode>
         <ns2:ExpirationDate>0823</ns2:ExpirationDate>
         <ns2:WalletType>ANDROID</ns2:WalletType>
         <ns2:ElectronicCommerceIndicator>07</ns2:ElectronicCommerceIndicator>
         <ns2:Cryptogram>2wABBJQ1AgAAAAAgJDUCAAAAAAA=</ns2:Cryptogram>
      </ns2:DeregistrationResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```