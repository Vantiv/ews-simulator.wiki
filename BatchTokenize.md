
## Mandatory request parameter(s)
1. PrimaryAccountNumber
2. RollupId

## Available customization(s)
1. Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) for every transaction in the batch.

## Example

Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) for every transaction in the batch.

Each card in the batch will have different error responses based on the last three digits of PAN.

| Request           | Response                                         |
|-------------------|--------------------------------------------------|
| PAN: 1234567890123| Token: 9876543210123, TokenNewlyGenerated: false |
| PAN: 123456000    | Token: 543216000, TokenNewlyGenerated: true      |
| PAN: 1234567890004| Error: Invalid Request (ID:4)                    |

_Tokens will not be generated for cards after encountering the first error. For instance if there are 500 cards in a batch and an error is encountered on 420th card, there will be only 420 tokens generated (the last one being the error token)._

## Sample Requests and Responses

### Request without card error
Based on the number of cards in the batch, tokens will be generated in the _BatchTokenResponse_.

```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1" xmlns:urn1="urn:com:vantiv:types:encryption:common" xmlns:urn2="urn:com:vantiv:types:encryption:cards:v1">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken>
            <wsse:Username>userCheck</wsse:Username>
            <wsse:Password>passwordCheck</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:BatchTokenizeRequest merchant-ref-id="334">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890123</urn2:PrimaryAccountNumber>
         </urn:Card>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890223</urn2:PrimaryAccountNumber>
         </urn:Card>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890123</urn2:PrimaryAccountNumber>
         </urn:Card>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890223</urn2:PrimaryAccountNumber>
         </urn:Card>
      </urn:BatchTokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

### Response without card error
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:BatchTokenizeResponse merchant-ref-id="334" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:Token>
            <ns4:TokenValue>9876543210123</ns4:TokenValue>
            <ns4:TokenNewlyGenerated>false</ns4:TokenNewlyGenerated>
         </ns2:Token>
         <ns2:Token>
            <ns4:TokenValue>9876543210223</ns4:TokenValue>
            <ns4:TokenNewlyGenerated>false</ns4:TokenNewlyGenerated>
         </ns2:Token>
         <ns2:Token>
            <ns4:TokenValue>9876543210123</ns4:TokenValue>
            <ns4:TokenNewlyGenerated>false</ns4:TokenNewlyGenerated>
         </ns2:Token>
         <ns2:Token>
            <ns4:TokenValue>9876543210223</ns4:TokenValue>
            <ns4:TokenNewlyGenerated>false</ns4:TokenNewlyGenerated>
         </ns2:Token>
      </ns2:BatchTokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

### Request with card error
Though there are three cards in the following request, it will respond with only two tokens, one of which being the error token.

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
      <urn:BatchTokenizeRequest merchant-ref-id="334">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890123</urn2:PrimaryAccountNumber>
         </urn:Card>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890004</urn2:PrimaryAccountNumber>
         </urn:Card>
         <urn:Card>
            <urn2:PrimaryAccountNumber>1234567890223</urn2:PrimaryAccountNumber>
         </urn:Card>
      </urn:BatchTokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

### Response with card error
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:BatchTokenizeResponse merchant-ref-id="334" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:Token>
            <ns4:TokenValue>9876543210123</ns4:TokenValue>
            <ns4:TokenNewlyGenerated>false</ns4:TokenNewlyGenerated>
         </ns2:Token>
         <ns2:Token>
            <ns3:Error>
               <ns3:message>Invalid request (syntax error).</ns3:message>
               <ns3:code>INVALID_REQUEST</ns3:code>
               <ns3:id>4</ns3:id>
            </ns3:Error>
         </ns2:Token>
      </ns2:BatchTokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```