# Building mbeddr

Building mbeddr is pretty easy. It requires only a working Java 8 installation on your machine. Except you want to build and run the tests but more on that later.

After cloning the repo the only thing you need to do is running:


```
# on Mac/Linux
./gradlew

# on Windows
gradlew.bat
```

This will start the build and build everything of the mbeddr platform and the mbeddr C languages on top of it. It will not run any of the test!

## Setting up your local MPS
As you might have noticed the build will download its own MPS version to run the build. It will not touch any of you locally installed MPS version(s) unless you tell it to do so.

In order to use mbeddr some plugins need to be deployed into your local MPS. 

To do so you run:

```
# On Mac/Linux
./gradlew install "-PMPS_Installation=<path to MPS>"
# Don't forget that on MAC this has to point to the Contents subdir instead of the MPS.app dir!

# On Windows
gradlew.bat install "-PMPS_Installation=<path to MPS>"
```

Currently this will rebuild some of the plugins no matter if they have been build before or not and takes about 4 minutes.

