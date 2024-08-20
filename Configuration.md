# Quick Start Guide
## Enable flow
Candour id authentication flow is enabled in file `$IDP_HOME/conf/authn/authn.properties`.

`# Regular expression matching login flows to enable, e.g. IPAddress|Password`

`idp.authn.flows = candourid`

## Set Candour API configuration
Candour API location and credentials are set in `$IDP_HOME/conf/authn/candourid.properties`. Replace the defaults with the API location and credentials your client should be using.

`#### Candour API access properties` 

`# Candour API location.`

`candour.apiURI = https://rest-sandbox.candour.fi/v1`

`# Candour API client public key.`

`candour.clientPublicKey = 4c75a6b6-88e5-4365-972b-f88edb7f14e8`

`# Candour API client hmac key. Place it to a file you store secrets to.`

`candour.clientHmacKey = d818a281-3226-4615-8455-7a004894ca97`

## Have a go
This should be enough. You should be able to have a go now. Candour authentication flow will direct you to Candour to authenticate using the parameters defined in `$IDP_HOME/conf/authn/candourid.properties`.

# Attributes

# Advanced requests