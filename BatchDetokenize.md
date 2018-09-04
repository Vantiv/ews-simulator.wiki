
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
| token: 1234567890123 _(Valid Token)_ | PAN: 1234569870123 _(All digits except first 6 and last 4 reversed)_|
| token: 1234567890004 _(Error Token)_ | Error: Invalid Request (ID:4)                           |

_Cards will not be generated for tokens after encountering the first error. For instance if there are 500 tokens in a batch and an error is encountered on 420th token, there will be only 420 cards generated (the last one being the error card)._


## Sample Request

### Request without Error Tokens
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

### Response without Error Tokens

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

### Request with Error Tokens

_The following request will has three tokens, but the response will only generate two cards, because the second token will simulate an invalid request error, which ends with abruptly terminates processing the rest of the tokens._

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
            <urn2:TokenValue>1234567890004</urn2:TokenValue>
         </urn:Token>
         <urn:Token>
            <urn2:TokenValue>1234567890123</urn2:TokenValue>
         </urn:Token>
      </urn:BatchDetokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```


### Response with Error tokens
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:BatchDetokenizeResponse merchant-ref-id="123" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:Card>
            <ns4:PrimaryAccountNumber>3000100011118566</ns4:PrimaryAccountNumber>
         </ns2:Card>
         <ns2:Card>
            <ns3:Error>
               <ns3:message>Invalid request (syntax error).</ns3:message>
               <ns3:code>INVALID_REQUEST</ns3:code>
               <ns3:id>4</ns3:id>
            </ns3:Error>
         </ns2:Card>
      </ns2:BatchDetokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```