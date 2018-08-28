
## Mandatory request parameter(s)
1. RollupId
2. Token

## Available customization(s)
1. PAN is generated from Token by keeping the last four digits same as the PAN. The rest of the digits are reversed.
2. AccountType is based on the last two digits % 4 of the token value. 

| Last two digits of token % 4 | Account Type |
|-----------------------------------|----------------|
| 0 | Checking | 
| 1 | Savings | 
| 2 | Corporate Checking        |
| Rest | Corporate Savings | 
3. Routing number is the last 6 digits of the PAN derived in step 1.


## Example

| Request        | Response                                       |
|----------------|------------------------------------------------|
| Token: 1234567890 | PAN: 6543217890, AccountType: Corporate Checking, Routing number: 567890 |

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
      <urn:ECheckDetokenizeRequest merchant-ref-id="?">
         <urn:Merchant>
            <urn:RollupId>123</urn:RollupId>
         </urn:Merchant>
         <urn:Token>
            <urn2:tokenValue>1234567890120</urn2:tokenValue>
         </urn:Token>
      </urn:ECheckDetokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope>
```