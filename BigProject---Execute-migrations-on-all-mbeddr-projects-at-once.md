1) Open project `mbeddr.core\tools\BigProject` with Intellij Idea (community edition)
2) In Idea click in the menu on `Run > Run BigProjectGenerator`  
  a) In case an SDK is not configured, follow the error message in the bottom right corner or via project settings and select a Java 11 SDK installed on your system   
  b) use "default" for project language level  
  c) In case project compiler output path is not configured, set it to `mbeddr.core\tmp\BigProject`  
  d) Close and open the project again to run the project generator.  
3) Check generation feedback. It looks like this:
   ```
    === TOTAL ===
    Languages: 214
    Solutions: 305
    Devkits: 22
   ```
4) Open project `mbeddr.core\tools\BigProject` with MPS (currently 2020.3.3)
5) Wenn the migration wizards starts automatically, execute migrations, otherwise  
  a) Check for the popup "Migration suspended" in the right bottom corner. It will tell you, which languages are not build/deployed  
  b) (Re-)build all languages in that list (usually all languages and a set of solutions need to be build for the wizard to start automatically
		
