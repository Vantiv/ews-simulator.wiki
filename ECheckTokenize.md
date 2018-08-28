
## Mandatory request parameter(s)
1. RollupId
2. AccountNumber 
3. AccountType
4. RoutingNumber

## Available customization(s)
1. Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) treating account number as PAN.

## Example

Same as [Tokenize](https://github.com/Vantiv/ews-simulator/wiki/Tokenize) treating account number as PAN.

## Sample Request
```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1" xmlns:urn1="urn:com:vantiv:types:encryption:common" xmlns:urn2="urn:com:vantiv:types:encryption:echeck">
   <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id="asdsd">
            <wsse:Username>userCheck</wsse:Username>
            <wsse:Password>passwordCheck</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:ECheckTokenizeRequest merchant-ref-id="1234">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:Account>
            <urn2:AccountType>CHECKING</urn2:AccountType>
            <urn2:AccountNumber>1234000</urn2:AccountNumber>
            <urn2:RoutingNumber>123456789</urn2:RoutingNumber>
         </urn:Account>
      </urn:ECheckTokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:ECheckTokenizeResponse merchant-ref-id="1234" xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:echeck" xmlns:ns5="urn:com:vantiv:types:encryption:cards:v1">
         <ns2:Token>
            <ns4:tokenValue>3214000</ns4:tokenValue>
            <ns4:tokenNewlyGenerated>true</ns4:tokenNewlyGenerated>
         </ns2:Token>
      </ns2:ECheckTokenizeResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```