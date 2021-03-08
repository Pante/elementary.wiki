### The Elementary project is a suite of libraries that simplify creating and unit testing annotation processors
* Provides a real annotation processing environment rather than reimplementing [`javax.lang.model.*`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/package-summary.html) 
* Supports JUnit 5 while remaining unopinionated about which test assertion library is used
* Composable `Element` and `TypeMirror` matching 
* Utilities to reduce boilerplate code while creating annotation processors

Elementary provides JUnit 5 extensions under the `elementary` artifact that simplifies unit testing annotation processors with an emphasis on the developer's quality of life. An actual `javac` instance is invoked to provide a real annotation processing environment rather than mocking/reimplementing `javax.lang.model.*` which is error-prone and buggy. 

Please read [using elementary]() to get started.

Satisfactory is a `Element` and `TypeMirror` matching library designed to be composable and fluent. It was created from our experience working on Chimera's [typist](https://github.com/Pante/chimera) project. The library strives to make `Element` and `TypeMirror` matching code less verbose and more readable. 

Please read [using satisfactory]() to get started.

Utilitary is a library that provides frequently used utilities to simplify implementation of annotation processors. 

Please read [using utilitary]() to get started.

*** 
**Requires Java 11.** [**Why Java 11?**](https://github.com/Pante/elementary/wiki/faqwhy-does-elementary-require-java-11-and-above)

[![CI/CD](https://github.com/Pante/elementary/workflows/Elementary%20CI/CD/badge.svg)](https://github.com/Pante/elementary/actions?query=workflow%3ACI%2FCD)
[![Funding](https://img.shields.io/badge/%F0%9F%A4%8D%20-sponsorship-ff69b4?style=flat-square)](https://github.com/sponsors/Pante)
[![Codecov](https://codecov.io/gh/Pante/elementary/branch/master/graph/badge.svg)](https://codecov.io/gh/Pante/elementary)
[![Discord](https://img.shields.io/discord/140273735772012544.svg?style=flat-square)](https://discord.gg/uE4C9NQ)

#### Maven Repository
```XML
<repository>
  <id>elementary-releases</id>
  <url>https://repo.karuslabs.com/repository/elementary-releases/</url>
</repository>
```

***
#### Elementary - A suite of tools and JUnit extensions to test annotation processors and compilation
[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-releases/com/karuslabs/elementary/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-releases/com/karuslabs/elementary/)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-snapshots/com/karuslabs/elementary/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-snapshots/com/karuslabs/elementary/)
[![javadoc](https://img.shields.io/badge/javadoc-1.0.0-brightgreen.svg)](https://repo.karuslabs.com/repository/elementary/1.0.0/elementary/apidocs/index.html)
> _"If I have seen further that others, it is by standing on the shoulder of giants"_

This project is heavily inspired by Google's [compile-testing](https://github.com/google/compile-testing) project.

```XML
<!-- Requires JUnit 5.7.1 & above -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>5.7.1</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>com.karuslabs</groupId>
    <artifactId>elementary</artifactId>
    <version>1.0.0</version>
</dependency>
```

***
#### Satisfactory - A composable `Element` and `TypeMirror` matching library
[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-releases/com/karuslabs/satisfactory/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-releases/com/karuslabs/satisfactory/)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-snapshots/com/karuslabs/satisfactory/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-snapshots/com/karuslabs/satisfactory/)
[![javadoc](https://img.shields.io/badge/javadoc-1.0.0-brightgreen.svg)](https://repo.karuslabs.com/repository/elementary/1.0.0/satisfactory/apidocs/index.html)
```XML
<dependency>
    <groupId>com.karuslabs</groupId>
    <artifactId>satisfactory</artifactId>
    <version>1.0.0</version>
</dependency>
```

***
#### Utilitary - Contains frequently used utilities to simplify implementation of annotation processors.
[![releases-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-releases/com/karuslabs/utilitary/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-releases/com/karuslabs/utilitary/)
[![snapshots-maven](https://img.shields.io/maven-metadata/v/https/repo.karuslabs.com/repository/elementary-snapshots/com/karuslabs/utilitary/maven-metadata.xml.svg)](https://repo.karuslabs.com/service/rest/repository/browse/elementary-snapshots/com/karuslabs/utilitary/)
[![javadoc](https://img.shields.io/badge/javadoc-1.0.0-brightgreen.svg)](https://repo.karuslabs.com/repository/elementary/1.0.0/utilitary/apidocs/index.html)
```XML
<dependency>
    <groupId>com.karuslabs</groupId>
    <artifactId>satisfactory</artifactId>
    <version>1.0.0</version>
</dependency>
```





