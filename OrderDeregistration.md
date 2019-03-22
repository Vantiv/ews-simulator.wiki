
## Mandatory request parameter(s)
1. OrderLVT
2. Token
3. RollupId

## Available customization(s)
1. If OrderLVT starts with 3 and has the third digit among [6,7,8,9], then an error response will be generated. In other cases, response will have a CVV as the last three but one digits of the token value.

| Third digit of OrderLVT that starts with 3 | Error Response |
|-----------------------------------|----------------|
| 6 | GENERIC CHECKOUT_ID ERROR, ID: 9999 | 
| 7 | GENERIC CHECKOUT_ID ERROR, ID: 2 | 
| 8 | CHECKOUT_ID INVALID, ID: 4 | 
| 9 | CHECKOUT_ID NOT_FOUND, ID: 6| 

2. PAN is generated from the Registration Id value by reversing the first six digits and last four digits and keeping the rest of the digits same.
## Example

| Request        | Response                                       |
|----------------|------------------------------------------------|
| RollupId: 123, OrderLVT: 312345678912345678, Token: 6543212467890 | PAN: 6543216427890, CVV: 789 |
| RollupId: 123, OrderLVT: 326451234567891234, Token: 6543212467890 | PAN: 6543216427890, GENERIC CHECKOUT_ID ERROR, ID: 9999 |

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
      <urn:OrderDeregistrationRequest merchant-ref-id="123">
         <urn:Merchant>
            <urn:RollupId>1123</urn:RollupId>
         </urn:Merchant>
         <urn:OrderLVT>325451234567891234</urn:OrderLVT>
         <urn:Token>6543217890</urn:Token>
      </urn:OrderDeregistrationRequest>
   </soapenv:Body>
</soapenv:Envelope>
```


## Sample Response
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <ns2:OrderDeregistrationResponse xmlns:ns2="urn:com:vantiv:types:encryption:transactions:v1" xmlns:ns3="urn:com:vantiv:types:encryption:common" xmlns:ns4="urn:com:vantiv:types:encryption:cards:v1" xmlns:ns5="urn:com:vantiv:types:encryption:echeck">
         <ns2:RequestId>96d1bf4f-3b20-440a-b324-05f8b6b6eba6</ns2:RequestId>
         <ns2:CardSecurityCode>789</ns2:CardSecurityCode>
         <ns2:PrimaryAccountNumber>3000100011118566</ns2:PrimaryAccountNumber>
      </ns2:OrderDeregistrationResponse>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>

```