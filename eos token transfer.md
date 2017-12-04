# eos transfer

The `eos transfer` command transfers EOS token amounts between two accounts.
## JSON Arguments
### from
the name (not the public key) of the account FROM which the EOS will be taken
### to
the name (not the public key) of the account TO which the EOS will be given; must be different than the FROM account
### amount
a number greater than zero, with up to 4 digits of precision; the FROM account must have a balance of at least that amount or more
### memo
a text string 
## Command Line Arguments
### --scope
names the accounts that are affected by this transaction, i.e. the FROM and TO accounts
### --permission
names the permission required, in this case the `action` permission of the FROM account (or another permission that provides the same authorization)

## Format
eosc push message eos transfer '{"from":"*sender-account*","to":"*recipient-account*","amount":*amount-number*,"memo":"*text describing this transfer*"}'

## Example
To transfer **56.1234** EOS from account **sally** to account **jose** with a memo of **payment for pizza** you would issue this command:
`eosc push message eos transfer '{"from":"sally","to":"jose","amount":56.1234,"memo":"payment for pizza"}' --scope sally,jose --permission sally@active`
