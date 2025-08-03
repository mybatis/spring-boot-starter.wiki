f you use a snapshot version, please add the central portal snapshots repository setting in your pom.xml as follows:

```xml
<repository>
  <id>central-portal-snapshots</id>
  <name>Central Portal Snapshots</name>
  <url>https://central.sonatype.com/repository/maven-snapshots/</url>
  <snapshots>
    <enabled>true</enabled>
  </snapshots>
</repository>
```