If you are using Spring for Apache Hadoop with Hortonworks HDP 2.2 then you need to add the following repository to your Maven pom:

```
<repository>
  <id>spring-release</id>
  <name>Spring Release Repository</name>
  <url>http://repo.spring.io/libs-release</url>
</repository>
```

## Current: Spring for Apache Hadoop v2.0

If you build your own applications with Maven targeting Hortonworks HDP 2.2 then you can use the latest Spring for Apache Hadoop 2.1 release using a version of `2.1.0.RELEASE-hdp22`.

### Spring for Apache Hadoop application using Maven

We have recently started publishing "flavors" of the Spring for Apache Hadoop project built against different Hadoop distributions. This allows for better transitive dependency resolution.

The dependency to use for the Hortonworks HDP 2.2 "flavor" of spring-data-hadoop is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>2.1.0.RELEASE-hdp22</version>
</dependency>
```

Note: The hdp22 suffix for the spring-data-hadoop version will select the correct build that resolves the transitive dependencies for Hortonworks HDP 2.2.
