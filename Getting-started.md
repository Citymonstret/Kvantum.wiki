# Getting Started

## Getting the files
We recommend using a dependency manager, such as Maven or Gradle. We use JitPack as our maven repo. 

Repo Status: [![](https://jitpack.io/v/IntellectualSites/IntellectualServer.svg)](https://jitpack.io/#IntellectualSites/IntellectualServer)

### Maven
Add JitPack to your repository list:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
Add the IntellectualServer library as a dependency:
```xml
<dependency>
    <groupId>com.github.IntellectualSites</groupId>
    <artifactId>IntellectualServer</artifactId>
    <version>x.y.z</version>
</dependency>
``` 

### Gradle
Add JitPack as a repository:
```groovy
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
Add the IntellectualServer library as a dependency:
```groovy
dependencies {
	        compile 'com.github.IntellectualSites.IntellectualServer:Implementation:x.y.z'
}
```