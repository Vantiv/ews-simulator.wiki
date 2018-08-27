
## Mandatory request parameter(s)
1. Token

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
Insert sample request
```