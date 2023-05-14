# Local variables
## Secrets via Github
Go to Settings -> Security -> Secrets and variables -> Actions -> Repository secrets

## Secrets via Intellij
For this bot you need a Discord bot token. Even when running locally.

To insert the token via Intellij you can go to: Edit configurations

![image](https://github.com/SheepTheWeeb/Roboshi/assets/22888420/28d551c2-43de-4920-a225-81ed6da66f8e)

Modify options -> Add VM options

![image](https://github.com/SheepTheWeeb/Roboshi/assets/22888420/08743736-2188-45fe-94f5-6b82ac0e48bf)

Insert the token into the VM options textbox:
`-DdiscordBotToken=<token>`

## Properties
Use the property files in the resources folder:
e.g. application-local.properties for local environment

Note: These get pushed to repository. Don't store secrets in here.