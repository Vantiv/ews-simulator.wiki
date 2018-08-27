# Detokenize

## Requirement(s)
1. Token value in the request is required.

## Available customization(s)
1. PAN is generated from the Token value by keeping the last four digits same and reversing the rest of the digits.
2. If CVV2Requested is true, CVV value is derived from the last three digits of the token.
3. If ExpirationDateRequested is true, its value is constant '2308'

## Example

| Request        | Response                                       |
|----------------|------------------------------------------------|
| Token: 6543217890, CVV2Requested:true, ExpirationDateRequested: true | PAN: 1234567890, CardSecurityCode: 890, ExpirationDate: 2308 |

## Sample Request
```
soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:com:vantiv:types:encryption:transactions:v1">
      <soapenv:Header>
      <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd">
         <wsse:UsernameToken wsu:Id=" ">
            <wsse:Username>username</wsse:Username>
            <wsse:Password Type="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-username-token-profile-1.0#PasswordText">password</wsse:Password>
         </wsse:UsernameToken>
      </wsse:Security>
   </soapenv:Header>
   <soapenv:Body>
      <urn:DetokenizeRequest merchant-ref-id="?">
         <!--Optional:-->
         <urn:Merchant>
            <!--Optional:-->
            <urn:RollupId>1123</urn:RollupId>
         </urn:Merchant>
         <!--Optional:-->
         <urn:BillingFields>
            <!--Optional:-->
            <urn:MerchantId>?</urn:MerchantId>
            <!--Optional:-->
            <urn:Source>?</urn:Source>
            <!--Optional:-->
            <urn:Intent>?</urn:Intent>
         </urn:BillingFields>
         <!--Optional:-->
         <urn:Token>3000100011118566</urn:Token>
         <!--Optional:-->
         <urn:CVV2Requested>true</urn:CVV2Requested>
         <!--Optional:-->
         <urn:ExpirationDateRequested>true</urn:ExpirationDateRequested>
      </urn:DetokenizeRequest>
   </soapenv:Body>
</soapenv:Envelope> 
```