# Opzetten van een SOAP-service
Deze tutorial maakt inzichtelijk hoe je een SOAP webservice kan opzetten. Er wordt contract first gewerkt.

## Technologiën:
* Maven 3
* JAXWS
* JAXB

## Vooraf installeren:
* Maven 3 command line
* JDK Java 8

## Stap-1 Opzetten Maven web project vanaf scratch.
Ga naar je workspace open daar een cmd venster. Ga een Maven project maken op basis van een zg. archetype. Het commando `mvn archetype:generate` maakt een nieuw Maven project aan in je workspace. Vul ook de relevante parameters in `groupId`, `artifactId` en `archetypeArtifactId`.

    mvn archetype:generate -DgroupId=nl.hu.iac.soap -DartifactId=soap_berend -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false

Importeer binnen je favoriete IDE (IntelliJ, Eclipse) het project als een Maven project.

## Stap-2 Dependencies
Zorg dat je in de Maven pom.xml de juiste dependencies staan. 
* servlet-api (de Servlet api)
* jaxws-rt (de SOAP Webservice runtime implementatie)

Configuratie deel in de pom.xml:

    <dependency>
    	<groupId>javax.servlet</groupId>
    	<artifactId>servlet-api</artifactId>
    </dependency>
    <dependency>
    	<groupId>com.sun.xml.ws</groupId>
    	<artifactId>jaxws-rt</artifactId>
    </dependency>

Tekst?

