This page will provide information for developers working on the msbuild-maven-plugin.

## Code style
We are using the 'Maven checks' style convention which is enforced using the checkstyle plugin at build time.

## Unit testing
TODO

## Integration testing
We are using the Maven Verifier plugin (maven-verifier) to support integration test.

## Working in Eclipse
To work in Eclipse we recommend using the m2e plugin for Eclipse.
After importing the pom.xml you will need to configure the Eclipse checkstyle plugin manually as follows:
* TBC

## Minimal setup for integration tests

* Install Visual Studio 2010 Express (C++)
* Install the Windows SDK (for Windows 7) to get the x64 compiler
  * If you have already installed SP1 see http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=4422
* Update Visual Studio 2010 Express with Service Pack 1 (important to get MSBuild working)
* If you get the error 'The imported project "C:\Microsoft.Cpp.Default.props" was not found.' edit the registry as follows:
  * Go to HKLM\SOFTWARE\Microsoft\MSBuild\ToolsVersion\4.0
  * Add the String value VCTargetsPath = $(MSBuildExtensionsPath32)\Microsoft.Cpp\v4.0\
* If x64 project fails to build see http://stackoverflow.com/questions/3599079/windowssdkdir-is-not-set-correctly-in-visual-studio-2010 for registry changes to use the 7.1 SDK.
* You may also need to set an environment variable as follows: set PlatformToolset=Windows7.1SDK

These steps will also install .NET Framework v4.0 so that you have C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe installed.

* Install CppCheck v1.61
* Install CxxTest v4.2.1

Create a profile in your settings.xml which is activated by the special property 'msbuild-plugin-tools'
```xml
        <profile>
            <id>msbuild-plugin-tools</id>
            <activation>
                <activeByDefault>false</activeByDefault>
                <property>
                    <name>msbuild-plugin-tools</name>
                </property>
            </activation>
            <properties>
                <cppcheck.path>[path to]\Cppcheck\cppcheck.exe</cppcheck.path>
                <cxxtest.home>[path to]\cxxtest-4.2.1</cxxtest.home>
            </properties>
        </profile>
```
