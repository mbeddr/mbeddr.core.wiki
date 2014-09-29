# How to package RCP version of languages

This how-to explains how to package your languages into a custom MPS packaging that doesn't contain any "meta stuff". So you get a specialized just for your languages an nothing more. This tutorial assumes that you already know the basics of building and packaging languages/solutions with MPS and ANT.

## Terminology

#### Build solution
A solution primarily used for building plugins and languages. There is nothing special about it in MPS. Its more a convention that it is only used for build languages and plugins.

#### Build Project
A special root node the in the model which is needed to generate a XML build script from it. It contains all information needed for the build process. For instance languages that are build, dependencies on other build script and information about how to package the build artifacts.

#### Build Script
A XML file containing the actual steps executed by ANT. This is generated from the **Build Solution**.

#### Plugin
A Idea plugin definition created in a build script. A plugin contains several languages an solutions.

#### Build Layout
The Build Layout is a part of the build solution. It specifies the information how the plugins and languages should be packaged. It is used to create zip files for a single plugin or to bundle multiple plugins into a single zip file. Like any other content of a build solution these parts can be reused by other build solutions.

## Setting up the build project

First of all you need a build solution in your model. Now you have this open the ``com.mbeddr.mpsutil.rcpconfig.template`` solution and copy the content of the ``template`` build solution into your own. While you do this you will be asked to add some dependencies, you don't need all of them. The dependency on ``jetbrains.mps.ide.build`` is enough. Once you have finished it should look like this: **todo: add screenshot**

**todo: explain content**

## Adding your own plugins
Now you have a skeleton in which you can insert your plugins. The plugins reside in the ``plugins`` folder of the RCP. In this case it is easy because mbeddr already provides a complete package of its plugins. So I can directly include the contend of the zip file. To do so we need a dependency on the build script that creates the mbeddr zip file. It is named **todo**. If you have such a zip file you can do the same. If you don't you have to package you plugins manually (don't forget to include your dependencies, likes jars or other resources).
The RCP Layout should looks like this: **todo: screenshot**
Make sure you include your plugins into all of the three packages.

## Branding

## Troubleshooting