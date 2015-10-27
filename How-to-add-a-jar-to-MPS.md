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

##### Classloading issues

In some cases you might get conflicts with existing libraries that MPS already ships. For instance while using the `SAXBuilder`. In these cases you will get a class version exception or similar. As a work around you can set the classloader und the current thread while instantiating such classes:

```java
ClassLoader cl = Thread.currentThread().getContextClassLoader(); 
try { 
  Thread.currentThread().setContextClassLoader(this.getClass().getClassLoader()); 
  SAXBuilder sax = new SAXBuilder(); 
  return sax.build(f); 
} finally { 
  Thread.currentThread().setContextClassLoader(cl); 
}
```

This will prevent the exception but make sure to set the class loader back when you are finished. Also calling things written in MPS like behavior methods when the class loader is changes is like to not work and gives you all kind of strange exceptions.