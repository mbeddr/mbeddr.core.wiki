1. Open module properties
2. On "Common" tab, click on "+ Add Model Root"
3. Select "javaclasses"
4. Make sure the newly created "(java_classes)" entry is selected on the left-hand side
5. Select a folder containing jars or a jar on the right-hand side
6. Click "Models"

Now we should have stubs to reference things inside the jar from other MPS models. However, javac will still fail.

7. In module properties, open "Java" tab
8. If the module is a solution, select Solution kind "Other"
9. On libraries, click "+"
10. Select the folder or jar from step 5 above
