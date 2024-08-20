Candour API returns user claims in response to invitation result request. The claims are added as IdPAttributePrincipal to subjects principal. In practise this means that any claim returned from Candour may be resolved with 'Subject' DataConnector.

# Example
```
<AttributeDefinition id="candourName" xsi:type="Simple">
    <InputDataConnector ref="upstreamAttributes" attributeNames="name" />
</AttributeDefinition>

<DataConnector id="candourAttributes" xsi:type="Subject" />
```