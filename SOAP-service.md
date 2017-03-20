# Opzetten van een SOAP-service
Deze tutorial maakt inzichtelijk hoe je een SOAP webservice kan opzetten. Er wordt contract first gewerkt.

## Technologiën:
* Maven 3
* JAXWS
* JAXB

## Vooraf installeren:
* Maven 3 command line
* JDK Java 8

Opzetten Maven web project vanaf scratch.
Ga naar je workspace open daar een cmd venster.

    `mvn archetype:generate archetypeId=maven-archetype-webapp groupId=nl.hu.iac.soap artifactId=berend`

    `mvn archetype:generate -DgroupId=nl.hu.iac.soap -DartifactId=soap_berend -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false`

