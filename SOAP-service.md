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
    	<version>2.5</version>
    	<scope>provided</scope>
    </dependency>
    <dependency>
    	<groupId>com.sun.xml.ws</groupId>
    	<artifactId>jaxws-rt</artifactId>
    	<version>2.2.8</version>
    </dependency>

In de pom.xml moet je ook aangeven met welke versie van Java je werkt. Dat kan je doen via een Maven plugin. Dit xml element plaats je binnen `<build><plugins>`.

    <plugin>
    	<groupId>org.apache.maven.plugins</groupId>
    	<artifactId>maven-compiler-plugin</artifactId>
    	<version>3.5.1</version>
    	<configuration>
    		<source>1.8</source>
     		<target>1.8</target>
    	</configuration>
    </plugin>
Als je de `pom.xml` hebt aangepast moet je misschien binnen je IDE een maven `update project` uitvoeren.
## Stap-3 WSDL en XSD
Maak een source folder aan en plaats daar binnen 

## Stap-4 Servlets configureren

## Stap-4 WSDL en XSD
