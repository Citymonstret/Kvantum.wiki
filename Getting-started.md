# Getting Started

## Getting the files
We recommend using a dependency manager, such as Maven or Gradle. We use JitPack as our maven repo. 

Repo Status: [![](https://jitpack.io/v/IntellectualSites/Kvantum.svg)](https://jitpack.io/#IntellectualSites/Kvantum)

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
Add the Kvantum library as a dependency:
```xml
<dependency>
    <groupId>xyz.kvantum.Kvantum</groupId>
    <artifactId>Implementation</artifactId>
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
Add the Kvantum library as a dependency:
```groovy
dependencies {
   compile 'xyz.kvantum.Kvantum:Implementation:x.y.z'
}
```

### Version
Replace `x.y.z` with the version you wish to use. You can use any commit hash, any release tag or `master-SNAPSHOT` to get the latest commit. 

If you are using Gradle, and opt to use `master-SNAPSHOT` then you also need to add:
```groovy
configurations.all {
    resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
}
``` 
to your `build.gradle`