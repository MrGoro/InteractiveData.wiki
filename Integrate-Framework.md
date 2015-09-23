# Maven Dependencies
Add the following dependendy to your Maven pom.xml to use the core module of the framework.
```
<dependency>
    <groupId>com.github.mrgoro</groupId>
    <artifactId>interactive-data-core</artifactId>
    <version>1.0</version>
</dependency>
```
Ideally you should add another integration module, e.g. for the Spring Framework.
```
<dependency>
    <groupId>com.github.mrgoro</groupId>
    <artifactId>interactive-data-spring</artifactId>
    <version>1.0</version>
</dependency>
```
**Note:** Until the release of the first stable version InteractiveData cannot deploy to Maven Central. Use one of the following ways to access artifacts of snapshot versions.

## Snapshot Repository
Snapshots are deployed to OSSRH Snapshot Repository. Add the snapshot repository to your maven project by
adding the following to your pom.xml:
```
<repositories>
    <repository>
        <id>ossrh.sonatype.snapshots.deploy</id>
        <name>OSSRH snapshot repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```
## Install to local repository
Alternatively you can download the source and install the current version to your local maven repository.
Run the following commands:
```
git clone https://github.com/MrGoro/InteractiveData.git
cd InteractiveData
mvn clean install
```
This will clone this repository to a local folder and install the artifacts to your local maven repository.

# Spring Boot Starter
Interactive Data has a starter template for an easy start with Spring Boot. This will also auto configure
everything for direct start. Add the following dependency to your Spring Boot Project.
```
<dependency>
    <groupId>com.github.mrgoro</groupId>
    <artifactId>interactive-data-spring-boot-starter</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
To start a new project from scatch use [start.spring.io](https://start.spring.io/) to initzialize a Spring Boot project.