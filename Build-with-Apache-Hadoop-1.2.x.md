## Current: Spring for Apache Hadoop v2.0

If you build your own applications with Maven targeting Apache Hadoop 1.2.1 then you can use the latest Spring for Apache Hadoop 2.0.x release using a version of `2.0.0.RELEASE-hadoop12`.

### Spring for Apache Hadoop v2.0 application using Maven

The current dependency to use for spring-data-hadoop with Apache Hadoop 1.2.1 is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>2.0.0.RELEASE-hadoop12</version>
</dependency>
```

Note: The hadoop12 suffix for the spring-data-hadoop version will select the correct build that resolves the transitive dependencies for Apache Hadoop 1.2.1.

## Previous: Spring for Apache Hadoop v1.0

If you prefer to use Spring for Apapche Hadoop version 1.0 when building your own applications with Maven targeting Apache Hadoop 1.2.1 then you can use a version of `1.0.2.RELEASE`.

### Spring for Apache Hadoop v1.0 application using Maven

The dependency to use for spring-data-hadoop with Apache Hadoop 1.2.1 is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>1.0.2.RELEASE</version>
</dependency>
```
