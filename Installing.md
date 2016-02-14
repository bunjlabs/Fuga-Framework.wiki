Whe use Maven as build system. Due to the fact that whe still in active developming whe don't have stable or beta versions. But you can manualy download and install snapshot releases from GitHub. Anyway, you can also feel free to use our maven snapshot repository:
```
<dependency>
  <groupId>com.bunjlabs</groupId>
  <artifactId>fuga</artifactId>
  <version>0.3.0-SNAPSHOT</version>
</dependency>
<repositories>
  <repository>
    <id>bunjlabs.repo</id>
    <name>Bunjlabs Maven Snapshots Repository</name>
    <url>http://maven.bunjlabs.com/snapshots</url>
  </repository>
</repositories>
```