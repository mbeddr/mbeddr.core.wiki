Building mbeddr is pretty easy. It requires only a working Java 8 installation on your machine. Except you want to build and run the tests but more on that later.

After cloning the repo the only thing you need to do is running:


```
# on Mac/Linux
./gradlew

# on Windows
gradlew.bat
```

This will start the build and build everything of the mbeddr platform and the mbeddr C languages on top of it. It will not run any of the test!

### Setting up your local MPS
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


### Installing additional tools
Running tests and using all of mbeddr like the debugger and `Makefile` execution, requires some additional tools. There are different ways to get theses tool depending on the platform that you work on. We currently officially support Windows and macOS. Linux support is provided on a best afford bases (Pull requests are always welcome!). On Linux simply use the normal way of your distro to install the tool mentioned above.

#### Windows
We recommend to use [mingw](http://www.mingw.org) to install the needed tools. The packages to install are:

* mingw32-gcc (v 4.8.1)
* mingw32-make (v 3.82.90-2)
* mingw32-gdb (v 7.6.1)
* msys-base (v 2013072300)
* msys-coreutils (v 5.97-3)

Additionally you will need to install [Ant](https://wiki.apache.org/ant/AntOnWindows) and [Graphviz](http://graphviz.org/Download_windows.php)

#### macOS
On macOS you will need XCode which you can get for free from [Apple](https://developer.apple.com/xcode/). After you have download it you need to run the following command to install the command line tools:
```
xcode-select --install
```  

This will download some additional components and install them.

To install our other dependencies like Ant we recommend to use [Homebrew](https://brew.sh).

You will need to install these packages:

* ant
* graphviz

Unfortunately you can't use the GDB version which homebrew would install out of the box because we rely on a specific version on macOS. But we provide a custom repository for homebrew which will allow you to install it:

```
brew tap mbeddr/mbeddr
brew update
brew install gdb76
```


### Running tests

