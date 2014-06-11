## Current: Spring for Apache Hadoop v2.0

If you build your own applications with Maven targeting Apache Hadoop 2.2.x then you can use the latest Spring for Apache Hadoop 2.0.x release using a version of `2.0.0.RELEASE`.

### Spring for Apache Hadoop application using Maven

We have recently started publishing "flavors" of the Spring for Apache Hadoop project built against different Hadoop distributions. This allows for better transitive dependency resolution.

The dependency to use for the Apache Hadoop 2.2.x "flavor" (which is the default) of spring-data-hadoop is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>2.0.0.RELEASE</version>
</dependency>
```

## Previous: Spring for Apache Hadoop v1.0

If you prefer to use Spring for Apapche Hadoop version 1.0 when building your own applications with Maven targeting Apache Hadoop 2.2.x then you can use a version of `1.0.2.RELEASE-hadoop22`.

### Spring for Apache Hadoop application using Maven

The dependency to use for the Apache Hadoop 2.2.x "flavor" of spring-data-hadoop is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>1.0.2.RELEASE-hadoop22</version>
</dependency>
```

Note: The hadoop22 suffix for the spring-data-hadoop version will select the correct build that resolves the transitive dependencies for Apache Hadoop 2.2.0.
