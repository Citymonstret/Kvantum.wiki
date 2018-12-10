# Getting Started

## Getting the files
We recommend using a dependency manager, such as Maven or Gradle.

### Maven
Add JitPack to your repository list:
```xml
<repositories>
    <repository>
        <id>Incendo</id>
        <url>https://incendo.org/mvn/repository/maven-releases/</url>
    </repository>
</repositories>
```
Add the Kvantum library as a dependency:
```xml
<dependency>
    <groupId>xyz.kvantum</groupId>
    <artifactId>Implementation</artifactId>
    <version>1.3</version>
</dependency>
``` 

### Gradle
Add JitPack as a repository:
```groovy
allprojects {
	repositories {
		...
		maven { url 'https://incendo.org/mvn/repository/maven-releases/' }
	}
}
```
Add the Kvantum library as a dependency:
```groovy
dependencies {
   compile group: 'xyz.kvantum', name: 'Implementation', version: '1.3'
}
```