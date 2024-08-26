Candour authentication parameters are statically in `$IDP_HOME/conf/authn/candourid.properties`. This is not always enough. If you have a need to modify authentication parameters runtime, i.e. require for instance Candour to match the users name, you may define a `candour.invitationRequestPayloadStrategy` bean to resolve the request. Here is a example bean with it's helper beans placed to `$IDP_HOME/conf/global.xml`. Naming of fields follows members in property files.

```
       <!-- Deployer defined function for setting request payload. -->
       <bean id="candour.invitationRequestPayloadStrategy" parent="shibboleth.ContextFunctions.Scripted" factory-method="inlineScript"
           p:customObject-ref="candour.invitationRequestPayloadStrategy.candourInvitationRequestPayload" scope="prototype">
           <constructor-arg>
               <value>
                   <![CDATA[
                   // First and lastname are really resolved traveling profile request context that is set as 'input'
                   var lastName = "Virtanen";
                   var firstName = "Pertti Perus";
                   custom.setTries(1);
                   custom.getAllowedVerificationMethods().setRfidApp(true);
                   custom.getAllowedVerificationDocuments().setIdCard(true);
                   custom.getResultProperties().setNameScore(true);
                   custom.getUser().setLastName(lastName);
                   custom.getUser().setFirstName(firstName);
                   custom.getEnforceValues().setNameScore(80);
                   custom;
                   ]]>
               </value>
           </constructor-arg>
       </bean>
       
       <bean id="candour.invitationRequestPayloadStrategy.candourInvitationRequestPayload"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.CandourInvitationRequestPayload" scope="prototype"
               p:allowedVerificationMethods-ref="candour.invitationRequestPayloadStrategy.AllowedVerificationMethods"
               p:allowedVerificationDocuments-ref="candour.invitationRequestPayloadStrategy.AllowedVerificationDocuments"
               p:resultProperties-ref="candour.invitationRequestPayloadStrategy.ResultProperties"
               p:user-ref="candour.invitationRequestPayloadStrategy.User"
               p:enforceValues-ref="candour.invitationRequestPayloadStrategy.EnforceValues" />

           <bean id="candour.invitationRequestPayloadStrategy.AllowedVerificationMethods"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.AllowedVerificationMethods" scope="prototype"
               p:idWeb="%{candour.allowedVerificationMethods.idWeb:#{null}}"
               p:rfidApp="%{candour.allowedVerificationMethods.rfidApp:#{null}}"
               p:idApp="%{candour.allowedVerificationMethods.idApp:#{null}}" />

           <bean id="candour.invitationRequestPayloadStrategy.AllowedVerificationDocuments"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.AllowedVerificationDocuments" scope="prototype"
               p:passport="%{candour.allowedVerificationDocuments.passport:#{null}}"
               p:idCard="%{candour.allowedVerificationDocuments.idCard:#{null}}" />

           <bean id="candour.invitationRequestPayloadStrategy.ResultProperties"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.ResultProperties" scope="prototype"
               p:name="%{candour.resultProperties.name:#{null}}"
               p:nameMatch="%{candour.resultProperties.nameMatch:#{null}}"
               p:nameScore="%{candour.resultProperties.nameScore:#{null}}"
               p:dateOfBirth="%{candour.resultProperties.dateOfBirth:#{null}}"
               p:dateOfBirthMatch="%{candour.resultProperties.dateOfBirthMatch:#{null}}"
               p:nationalIdentificationNumber="%{candour.resultProperties.nationalIdentificationNumber:#{null}}"
               p:idNumber="%{candour.resultProperties.idNumber:#{null}}"
               p:idDocumentType="%{candour.resultProperties.idDocumentType:#{null}}"
               p:idExpiration="%{candour.resultProperties.idExpiration:#{null}}"
               p:idIssuer="%{candour.resultProperties.idIssuer:#{null}}"
               p:nationality="%{candour.resultProperties.nationality:#{null}}"
               p:sex="%{candour.resultProperties.sex:#{null}}"
               p:selfieImage="%{candour.resultProperties.selfieImage:#{null}}"
               p:idMrzImage="%{candour.resultProperties.idMrzImage:#{null}}"
               p:idOtherImage="%{candour.resultProperties.idOtherImage:#{null}}"
               p:idChipImage="%{candour.resultProperties.idChipImage:#{null}}" />

           <bean id="candour.invitationRequestPayloadStrategy.User"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.User" scope="prototype"
               p:firstName="%{candour.user.firstName:#{null}}"
               p:lastName="%{candour.user.lastName:#{null}}"
               p:dateOfBirth="%{candour.user.dateOfBirth:#{null}}"
               p:nationalIdentificationNumber="%{candour.user.nationalIdentificationNumber:#{null}}"
               p:idNumber="%{candour.user.idNumber:#{null}}"
               p:expirationDate="%{candour.user.expirationDate:#{null}}"
               p:issuingCountry="%{candour.user.issuingCountry:#{null}}"
               p:nationality="%{candour.user.nationality:#{null}}"
               p:identifier="%{candour.user.identifier:#{null}}"
               p:sex="%{candour.user.sex:#{null}}" />

           <bean id="candour.invitationRequestPayloadStrategy.EnforceValues"
               class="fi.csc.shibboleth.plugin.candourid.messaging.impl.EnforceValues" scope="prototype"
               p:dateOfBirth="%{candour.enforceValues.dateOfBirth:#{null}}"
               p:nationalIdentificationNumber="%{candour.enforceValues.nationalIdentificationNumber:#{null}}"
               p:expirationDate="%{candour.enforceValues.expirationDate:#{null}}"
               p:issuingCountry="%{candour.enforceValues.issuingCountry:#{null}}"
               p:nationality="%{candour.enforceValues.nationality:#{null}}"
               p:sex="%{candour.enforceValues.sex:#{null}}"
               p:nameScore="%{candour.enforceValues.nameScore:#{null}}" />
```