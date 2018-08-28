
## Mandatory request parameter(s)
1. PrimaryAccountNumber

## Available customization(s)
1. Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) for every transaction in the batch.

## Example

Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) for every transaction in the batch.

## Sample Request
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1" xmlns:urn1="urn:com:vantiv:types:encryption:common" xmlns:urn2="urn:com:vantiv:types:encryption:cards:v1">
   <soapenv:Header>
         <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id="asdsd">
            <wsse:Username>Kartik</wsse:Username>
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