The msbuild-maven-plugin aims to make it as simple as possible to create a pom by using sensible defaults. 

To build a Win32 project Release configuration all you need is the following:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.myorg</groupId>
    <artifactId>myfirst-msbuild-artifact</artifactId>
    <version>1-SNAPSHOT</version>
    <packaging>msbuild-solution</packaging>

    <build>
        <plugins>
            <plugin>
                <groupId>uk.org.raje.maven.plugins</groupId>
                <artifactId>msbuild-maven-plugin</artifactId>
                <version>0.2</version>
                <extensions>true</extensions>
                <configuration>
                    <msbuildPath>path/to/msbuild.exe</msbuildPath>
                    <projectFile>${basedir}/hello-world.sln</projectFile>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

If you want to build both Release and Debug configurations for Win32 add the following to the &lt;configuration&gt; of the plugin:
```xml
<platforms>
    <platform>
        <name>Win32</name>
        <configurations>
            <configuration>
                <name>Release</name>
            </configuration>
            <configuration>
                <name>Debug</name>
            </configuration>
        </configurations>
    </platform>
</platforms>
```
