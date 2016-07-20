This document describes how to setup a build for MPS projects that are based on the mbeddr platform or on mbeddr. If your project depends on mbeddr, please continue reading in section [mbeddr](#mbeddr), otherwise, please continue reading in section [mbeddr Platform](#mbeddrPlatform).

# <a name="mbeddrPlatform"></a>mbeddr Platform

This section describes a template that we have created for illustrating how to setup a build for the mbeddr platform. Further, we discuss for an example Base Language extension using the platform how to setup a build script by using the template.

## Build Script Template
We have created a template illustrating how to setup a MPS build script for building a MPS project on top of the mbeddr platform. This template is named [platform-extension.template](http://localhost:8080/select/com.mbeddr.build/r:fdbb1bf0-18e7-434d-a58c-3f2b4dbf847d/4938592026144194254/) and is shipped with the mbeddr platform distribution that can be found on the [release page](https://github.com/mbeddr/mbeddr.core/releases). If you use the mbeddr platform from sources, you can find the template inside the the mbeddr build project that can be found here: mbeddr.core/code/languages/com.mbeddr.build. 

This template declares on top (see screenshot below) a set of macros that we use for resolving paths during the build, e.g., **mps.home** refers to your MPS installation, **artifacts.root** points to a file system location where all of your dependencies, such as the mbeddr platform, will be located, finally, **platform.distribution.artifacts** refers to the location of the mbeddr platform distribution, a build artifact representing the compiled and packaged mbeddr platform release. We will later demonstrate how to overwrite the specified paths for **mps.home** and **artifacts.root**, therefore please ignore these macros for now.

![Macros defined in build script template](https://github.com/mbeddr/mbeddr.core/master/documentation/wiki/build/images/macros.png)

Below the macros section is the dependencies section (see screenshot below) that defines by referencing build scripts a set of artifacts that have to be present at build time. In our template we define dependencies on **mps**, **mpsBuild** and **mpsDebuggerPlugin**, all three coming with MPS. Further, we use the previously described **mps.home** macro for telling the build to resolve these artifacts from the MPS installation. You can specify such locations by typing an opening parenthesis ('(') behind the build script name. Besides MPS, we also
define a dependency on the **com.mbeddr.platform.distribution** build script, which is responsible for packaging
all plugins being shipped with the mbeddr platform.

![Build time Dependencies defined in build script template](https://github.com/mbeddr/mbeddr.core/master/documentation/wiki/build/images/dependencies.png)

Below the dependencies section is the **project structure** that is used for configuring the build, describing plugin descriptors and listing all solutions and languages that should be build. On top of this section we have **generator options** being used for configuring the code generator with the same options that we use in mbeddr. Next, **java options** configures the Java compiler being used for compiling languages and solutions containing Base Language code. Below is an **idea plugin** 



## Example
Besides the template, we have also created an example project 

## Retrieving the Platform Release
<describe the Gradle script we have for that>

# <a name="mbeddr"></a> mbeddr
## Templates
## Build Scripts

## mbeddr Release
<describe the Gradle script we have for that>