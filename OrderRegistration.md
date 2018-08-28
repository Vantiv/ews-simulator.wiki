
## Mandatory request parameter(s)
1. RollupId
2. CardSecurityCode

## Available customization(s)
1. OrderLVT is a random value starting with 3

## Example
 Any valid request will respond with an OrderLVT that starts with the digit 3.

| Response                     |
|------------------------------|
| _OrderLVT_: 312345678901234567 |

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
         <urn:CardSecurityCode>101</urn:CardSecurityCode>
      </urn:OrderRegistrationRequest>
   </soapenv:Body>
</soapenv:Envelope>
```