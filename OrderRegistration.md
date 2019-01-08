
## Mandatory request parameter(s)
1. RollupId
2. CardSecurityCode

## Available customization(s)
1. OrderLVT is an 18 digit value starting with 3 followed the CVV repeated for 17 characters with excess digits cropped off the end or 17 zeroes for an empty CVV.

## Example
 Any valid request will respond with an OrderLVT that starts with the digit 3.

| Request        | Response                                       |
|----------------|------------------------------------------------|
| CardSecurityCode: 123 | OrderLVT: 312312312312312312 |


## Sample Request
```
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id="asdsd">
            <wsse:Username>userCheck</wsse:Username>
            <wsse:Password>passwordCheck</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:OrderRegistrationRequest merchant-ref-id="">
         <urn:Merchant>
            <urn:RollupId>101</urn:RollupId>
         </urn:Merchant>
         <urn:CardSecurityCode>123</urn:CardSecurityCode>
      </urn:OrderRegistrationRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:OrderRegistrationResponse merchant-ref-id="" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:RequestId>a83cd129-d340-4249-89c6-e771c0e62424</ns2:RequestId>
         <ns2:OrderLVT>312312312312312312</ns2:OrderLVT>
      </ns2:OrderRegistrationResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```