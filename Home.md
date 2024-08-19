# Overview
Shibboleth IdP authentication flow plugin to authenticate user with [Candour ID](https://candour.fi) service. The plugin requires Shibboleth IdP V5+.

# Plugin installation
## Trustore
Truststore needs to be created only once. Download [truststore.asc](https://github.com/CSCfi/shibboleth-idp-plugin-candour-id/releases/download/v0.9.0-alpha.1/truststore.asc) and set the plugin truststore key as:

`$IDP_HOME/credentials/fi.csc.shibboleth.plugin.candourid/truststore.asc`

## Plugin

The plugin can then be installed by running

`$IDP_HOME/bin/plugin.sh -i https://github.com/CSCfi/shibboleth-idp-plugin-candour-id/releases/download/v0.9.0-alpha.1/shibboleth-idp-plugin-candourid-0.9.0-alpha.1.tar.gz`

### Plugin configuration files
As a result of successful installation following configuration file appears.

- `$IDP_HOME/conf/authn/candourid.properties` - main configuration file.
