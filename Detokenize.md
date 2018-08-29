
## Mandatory request parameter(s)
1. Token
2. RollupId
3. CVV2Requested
4. ExpirationDateRequested

## Available customization(s)
1. PAN is generated from the Token value by keeping the last four digits same and reversing the rest of the digits.
2. If CVV2Requested is true, CVV value is derived from the last three digits of the token.
3. If ExpirationDateRequested is true, its value is constant '0823'

## Example

| Request        | Response                                       |
|----------------|------------------------------------------------|
| RollupId: 123, Token: 3000100011118566, CVV2Requested:true, ExpirationDateRequested: true | PAN: 1111000100038566, CardSecurityCode: 566, ExpirationDate: 2308 |

## Sample Request
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id="asdsd">
            <wsse:Username>username</wsse:Username>
            <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-profile-1.0#PasswordText">passwordCheck</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:DetokenizeRequest merchant-ref-id="123">
         <urn:Merchant>
            <urn:RollupId>1123</urn:RollupId>
         </urn:Merchant>
         <urn:Token>3000100011118566</urn:Token>
         <urn:CVV2Requested>true</urn:CVV2Requested>
         <urn:ExpirationDateRequested>true</urn:ExpirationDateRequested>
      </urn:DetokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope> 
```

## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:DetokenizeResponse xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:RequestId>63493ff4-a354-49a4-a062-717f84b942f8</ns2:RequestId>
         <ns2:PrimaryAccountNumber>1111000100038566</ns2:PrimaryAccountNumber>
         <ns2:CardSecurityCode>566</ns2:CardSecurityCode>
         <ns2:ExpirationDate>0823</ns2:ExpirationDate>
      </ns2:DetokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>

```