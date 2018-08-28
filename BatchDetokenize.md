
## Mandatory request parameter(s)
1. RollupId
2. Token

## Available customization(s)
1. Same as [Detokenize](https://github.com/Vantiv/ews-simulator/wiki/Detokenize) for every transaction in the batch.
2. Default Account Number is generated if the token is invalid.

## Example

Same as [Detokenize](https://github.com/Vantiv/ews-simulator/wiki/Detokenize) for every transaction in the batch.

_The token value passed in the request will respond as follows,_

| Request                              | Response                                                |
|--------------------------------------|---------------------------------------------------------|
| token: 1234 _(Invalid Token)_        | PAN: 3000100011118566                                   |
| token: 1234567890123 _(Valid Token)_ | PAN: 9876543210123 _(All digits except last 4 reversed)_|

## Sample Request
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1" xmlns:urn1="urn:com:vantiv:types:encryption:common" xmlns:urn2="urn:com:vantiv:types:encryption:cards:v1">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id="asdsd">
            <wsse:Username>userCheck</wsse:Username>
            <wsse:Password>passwordCheck</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:BatchDetokenizeRequest merchant-ref-id="123">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:Token>
            <urn2:TokenValue>1234</urn2:TokenValue>
         </urn:Token>
         <urn:Token>
            <urn2:TokenValue>1234567890123</urn2:TokenValue>
         </urn:Token>
      </urn:BatchDetokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:BatchDetokenizeResponse merchant-ref-id="123" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:Card>
            <ns4:PrimaryAccountNumber>3000100011118566</ns4:PrimaryAccountNumber>
         </ns2:Card>
         <ns2:Card>
            <ns4:PrimaryAccountNumber>9876543210123</ns4:PrimaryAccountNumber>
         </ns2:Card>
      </ns2:BatchDetokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```