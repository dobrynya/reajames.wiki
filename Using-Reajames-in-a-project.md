Using Reajames in a project
===========================

Reajames is available on JCenter. You can add it to your project's dependencies as follows

### Gradle
```groovy
repositories {
    jcenter()
}

dependencies {
  compile "ru.reajames:reajames:$reajamesVersion"
}
```

### Maven
```xml
<repositories>
  <repository>
    <id>jcenter</id>
    <url>https://jcenter.bintray.com/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>ru.reajames</groupId>
    <artifactId>reajames<artifactId>
    <version>reajames.version</version>
  </dependency>
</dependencies>