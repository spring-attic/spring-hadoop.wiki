If you build your own applications with Maven targeting the Cloudera CDH4 then you can use the new Spring for Apache Hadoop 1.0.1 release using a version of `1.0.1.RELEASE-cdh4`.

### Spring for Apache Hadoop application using Maven

If you are using Spring for Apache Hadoop with Cloudera CDH4 then you need to add one of the following repositories to your Maven pom:

```
<repository>
  <id>cloudera</id>
  <name>Cloudera Repository</name>
  <url>https://repository.cloudera.com/artifactory/cloudera-repos/</url>
</repository>
```

*OR*

```
<repository>
  <id>spring-releases</id>
  <name>Spring Release Repository</name>
  <url>http://repo.spring.io/libs-release</url>
</repository>
```

Note: The Spring IO repository is caching Cloudera artifacts that the Spring for Apache Hadoop build is depending on.

We have recently started publishing "flavors" of the Spring for Apache Hadoop project built against different Hadoop distributions. This allows for better transitive dependency resolution.

The dependency to use for the Cloudera CDH4 "flavor" of spring-data-hadoop is:

```
<dependency>
  <groupId>org.springframework.data</groupId>
  <artifactId>spring-data-hadoop</artifactId>
  <version>1.0.1.RELEASE-cdh4</version>
</dependency>
```

Note: The cdh4 suffix for the spring-data-hadoop version will select the correct build that resolves the transitive dependencies for Cloudera CDH4.