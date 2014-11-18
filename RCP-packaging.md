# How to package RCP version of languages

This how-to explains how to package your languages into a custom MPS packaging that doesn't contain any "meta stuff". So you get a specialized just for your languages and nothing more. This tutorial assumes that you already know the basics of building and packaging languages/solutions with MPS and ANT.

## Terminology

#### MPS Distribution
Is the generic MPS distribution that can be download from jetbrains [here](https://www.jetbrains.com/mps/download/#generic) it is important to use this distribution and not a platform specific one. Only this distribution contains all the necessary files to create RCP.

#### Build solution
A solution primarily used for building plugins and languages. There is nothing special about it in MPS. Its more a convention that it is only used for build languages and plugins.

#### Build Project
A special root node the in the model which is needed to generate an XML build script from it. It contains all information needed for the build process. For instance languages that are build, dependencies on other build script and information about how to package the build artifacts.

#### Build Script
An XML file containing the actual steps executed by ANT. This is generated from the **Build Solution**.

#### Plugin
An Idea plugin definition created in a build script. A plugin contains several languages and solutions.

#### Build Layout
The Build Layout is a part of the build solution. It specifies the information how the plugins and languages should be packaged. It is used to create zip files for a single plugin or to bundle multiple plugins into a single zip file. Like any other content of a build solution these parts can be reused by other build solutions.

#### Branding
**todo**

## Setting up the build project

First of all you need a build solution in your model. Now you have this open the ``com.mbeddr.mpsutil.rcpconfig.template`` solution and copy the content of the ``template`` build solution into your own. While you do this you will be asked to add some dependencies, you don't need all of them. The dependency on ``jetbrains.mps.ide.build`` is enough. Once you have finished it should look like this: 

![build overview](overview.png "template overview")

##### Macros
The template has two macros, the first one ``version`` is used to name the zips and later in the optional branding. The second one ``mps.home`` is a path macro that should point to your MPS distribution.

##### Dependencies
There is only one dependency needed for the MPS files: ``mpsStandalone``. This is the place where you add the dependencies on your own build scripts to include your files.

##### Project Structure
There is no content here. But the optional Branding will be placed here.

##### Default Layout
The build layout contains 3 files, one for each platform. Beside the platform specific files those three zips should contain the plugins that you want to ship. We will talk about how to add them in the next section.


## Adding your own plugins
Now you have a skeleton in which you can insert your plugins. The plugins reside in the ``plugins`` folder of the RCP. In this case it is easy because mbeddr already provides a complete package of its plugins. So I can directly include the contents of the zip file. To do so we need a dependency on the build solution that creates the mbeddr zip file. It is named ``com.mbeddr.allInOne``. Then we put the content of the ``plugins`` folder to the plugins folder of our RCP build. If you have such a zip file you can do the same. If you don't, you have to package your plugins manually (don't forget to include your dependencies, like jars or other resources).
The RCP Layout should looks like this: 

![mbeddr plugins](mbeddr_plugins.png "mbeddr plugins")

Make sure you include your plugins into all of the three packages.

## Branding

MPS allows you to brand the RCP version of MPS that you build. The branding allows you to customize:

![branding](branding.png "branding")

##### Codename
An internal code name not shown to the user but used when fetching updates and plugins

##### Version
A version number presented to the user. It is also transmitted when the IDE looks for updates.

##### Full Name
The Name presented to the user in various places like the about screen or in the new project wizard.

##### Build Number
The build number of your IDE. It must have the following format ``{platform build number}.{applcation build number}`` where the platform build number must match the platform build number of your MPS. If this number doesn't match the platform build number of MPS some plugins will not load and your RCP build won't start. If have any issues loading certain plugins check if your platform build number is correct.

##### Build Date
A string representing the build date of your IDE. There is nothing special about this. As far as I know it is only used to show in the about screen.

##### Icons (16x16, 32x32 and 32x32 opaque)
Icon used in various places in the IDE and as a APP Icon of the Mac version of your RCP.

##### Splash Screen & Text Color
The splash screen shown at startup until the IDE is ready to use. Some information like the Fullname and the build number are rendered on it by MPS. You can change the color of the text with the text color property which must be the hex value of the color.

##### About Screen
The about screen used to show when the user clicks on "About {Full Name}" in some places in the RCP. The same text color specified in the splash screen is used to render some information on that screen.

##### Dialog Image
Image used for popup dialogs. Those appear rarely in MPS. Most likely in fatal error situations where IDE crashes completely.

##### Welcome Screen

![welcome screen](welcome_screen.png "welcome screen")

In the left upper corner is the **logo**, the text in the middle is the **caption** and right upper corner the **slogan**. All of these have to be images.

##### Update Website

There is no official documentation availabe for this. All of these information is based on observation ann reading the MPS sources.

###### Check Url

The check url must point to a update.xml file which contains the update informations. The xml should look like [this](https://www.jetbrains.com/mps/update.xml). You will find references to the other values in the branding there. If you plan to use this for notifying your users about updates you need to create a update.xml with similar information adapted for your RCP.

###### Update Url

The Url your RCP opens when it notices that there is an update though the check url.

###### Channel

The channel chosen from the update.xml.

## Custom file locations

Once you have your custom RCP build of MPS you will notice that it will still interfere with a normal MPS installation. For instance plugins, settings and cache are stored in the same location as for a normal MPS.  You can control the location of these with an idea.properties file which has to be placed in the `bin` directory of your RCP. A sample file might look like this:

```INI
#---------------------------------------------------------------------
# Uncomment this option if you want to customize path to MPS config folder
#---------------------------------------------------------------------
idea.config.path=${user.home}/.mbeddr/config

#---------------------------------------------------------------------
# Uncomment this option if you want to customize path to MPS system folder
#---------------------------------------------------------------------
idea.system.path=${user.home}/.mbeddr/system

#---------------------------------------------------------------------
# Uncomment this option if you want to customize path to user installed plugins folder
#---------------------------------------------------------------------
idea.plugins.path=${user.home}/.mbeddr/config/plugins

#---------------------------------------------------------------------
# Uncomment this option if you want to customize path to MPS logs folder. Make sure you are using forward slashes
#---------------------------------------------------------------------
idea.log.path=${user.home}/.mbeddr/system/log
```

For your RCP you should replace the `.mbeddr` in the paths with something that fits your product.
Once you have created a `idea.properties` file you have to place it in the bin folder of your RCP by adding a new copy rule to the build solution. First you need to remove the original `idea.properties` file from the zip:

![exclude original idea.properties](exclude.idea.properties.png "exclude original idea.properties")

Then you copy your custom file:

![copy idea.properties](idea.properties.png "copy idea.properties")

## Additional information

## Troubleshooting



