Ecore transformation tools is a set of plugins and APIs that permit transformation of EMF meta-models (Ecore/Xcore files) into MPS language structures, and transformation of models from EMF into MPS and vice versa. 

# User- Perspective

     From the user-perspective, the Ecore transformation tools are available as a pop-up menu within the respective contexts. 

1. Upon right-clicking the "Structure" aspect of a new Language, the "Import Ecore meta-model into MPS" is available as an option. The user simply chooses the corresponding meta-model file which will be imported as concepts(class, interface, and enums) inside the language.

2. Upon right-clicking a "Model", it is possible to either import an existing emf model instance or export the model as an XML file. The difference lies in the file choosers that follow.

*  For model exporter, the user begins with an existing model instance of a known meta-model (mps language), right clicks on the model instance and chooses the meta-model in EMF. The exported model instance is stored as an xml file in the file system (same location as the emf meta-model file).

* For model importer, the user begins with an empty model where he intends to import the instance(in MPS), chooses the xml model instance and the corresponding EMF meta-model. He also needs to choose the meta-model in MPS (language structure) that corresponds to the the EMF meta-model. This import is a step that needs to take place after the meta-model importer has been used. The imported model instance is available as nodes in the picked model.


