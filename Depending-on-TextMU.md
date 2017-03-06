See releases for the [latest version](https://github.com/dags-/TextMU/releases/latest).

### Gradle
```
repositories {
    ...
    maven {
        url 'https://jitpack.io'
    }
}

dependencies {
    ...
    compile ('com.github.dags-:TextMU:{insert_version}') {
        exclude module: 'spongeapi'
    }
}

// handle shading of dependencies
```
### Maven
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.dags-</groupId>
        <artifactId>TextMU</artifactId>
        <version>{insert_version}</version>
    </dependency>
</dependencies>

<!--- handle shading of dependencies --->
```
