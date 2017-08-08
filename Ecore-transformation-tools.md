Ecore transformation tools is a set of plugins and APIs that permit transformation of EMF meta-models (Ecore/Xcore files) into MPS language structures, and transformation of models from EMF into MPS and vice versa. 

# User- Perspective

From the user-perspective, the Ecore transformation tools are available as a pop-up menu within the respective contexts.
     

1. Upon right-clicking the "Structure" aspect of a new Language, the "Import Ecore meta-model into MPS" is available as an option. The user simply chooses the corresponding meta-model file which will be imported as concepts(class, interface, and enums) inside the language.

2. Upon right-clicking a "Model", it is possible to either import an existing emf model instance or export the model as an XML file. The difference lies in the file choosers that follow.

*  For the model exporter, the user begins with an existing model instance of a known meta-model (mps language), right clicks on the model instance and chooses the meta-model in EMF. The exported model instance is stored as an xml file in the file system (same location as the emf meta-model file).

* For the model importer, the user begins with an empty model where he intends to import the instance(in MPS), chooses the xml model instance and the corresponding EMF meta-model. He also needs to choose the meta-model in MPS (language structure) that corresponds to the EMF meta-model. This import is a step that needs to take place after the meta-model importer has been used. The imported model instance is available as nodes in the picked model.

# Developer perspective

From the developer perspective, the Ecore transformation tools are all in the _mbeddr.mpsutil_ languages within the _ecore_ virtual folder. There are two virtual sub-folders _impl_ and _tests_. The impl contains the plugins and runtime API and the tests contain the tests. The plugin code is available inside the solution suffixed with _.ui_. The rest of the folder comprises of runtime solutions and languages used internally by the model transformer and testing framework. These languages will be explained in the Design decision section.

# Design decisions
