Candour API returns user claims in response to invitation result request. 

The claims Candour API returns is controlled by `$IDP_HOME/conf/authn/candourid.properties`. See section about verification results for possible claims you may request. By default in the provided configuration only `name` is requested.

```
### What is wanted from results of the verification. At least one has to be set true.

## Name data extracted from ID document.
candour.resultProperties.name = true
```
The claims are added as IdPAttributePrincipal to subjects principal. Candour claims may be resolved with [Subject Data Connector](https://shibboleth.atlassian.net/wiki/spaces/IDP5/pages/3199504610/SubjectDataConnector).

## Example of resolving name claim.
```
<AttributeDefinition id="candourName" xsi:type="Simple">
    <InputDataConnector ref="candourAttributes" attributeNames="name" />
</AttributeDefinition>

<DataConnector id="candourAttributes" xsi:type="Subject" />
```