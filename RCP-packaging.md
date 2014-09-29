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

## Setting up the build project

First of all you need a build solution in your model. Now you have this open the ``com.mbeddr.mpsutil.rcpconfig.template`` solution and copy the content of the ``template`` build solution into your own. While you do this you will be asked to add some dependencies, you don't need all of them. The dependency on ``jetbrains.mps.ide.build`` is enough. Once you have finished it should look like this: **todo: add screenshot**

## Adding your own plugins
