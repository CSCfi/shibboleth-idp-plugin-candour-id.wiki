# Quick Start Guide
You need to set candour id as active authentication flow in file `$IDP_HOME/conf/authn/authn.properties`.

`# Regular expression matching login flows to enable, e.g. IPAddress|Password`

`idp.authn.flows = IPAddress|candourid`