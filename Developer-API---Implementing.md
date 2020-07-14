# Implementing the developer API

The API must be implemented through a local JAR file at the moment. There is no external repository. Here are two ways of doing so:

Implementing using Gradle:
```gradle
dependencies {
    compileOnly files('path/to/file.jar')
}
```

Implementing using Maven:
```mvn
<dependencies>
    <dependency>
        <groupId>io.github.battlepass</groupId>
        <artifactId>battlepass</artifactId>
        <version>LATEST</version>
        <systemPath>${project.basedir}/path/to/file.jar</systemPath>
        <scope>system</scope>
    </dependency>
</dependencies>
```

You may also want to read:
  * [Developer API - Creating Your Own Quest Types](https://github.com/Hyfe-JavaDebug/battlepass-wiki-v3/wiki/Developer-API---Creating-Your-Own-Quest-Types)
  * [Developer API - General API Methods](https://github.com/Hyfe-JavaDebug/battlepass-wiki-v3/wiki/Developer-API---General-API-Methods)