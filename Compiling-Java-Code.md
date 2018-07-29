### Compile Modules

```
javac -d out --module-source-path src -m bytecode.inspection
```
- Module has to be in the same package what is the name of the module

### Debug Information in Compiled Code

- It increases the size of the class files, thus increasing load time.
- During an execution this information is completely ignored (no difference in performance)
- Debugging information is meta information only.
- Use **-g** option of javac
- Useful for debugging purposes if we don't have source code 
- **BY DEFAULT**: without specifying **-g**
   - Only line numbers and source file information is generated
- Specifying **-g** includes local variable debugging information as well (We can see the real name of variables)

- What a debug info is included: -g:[keyword list] (comma separated list)

**source**: Source file debugging information.
**lines**: Line number debugging information.
**vars**: Local variable debugging information.

- **-g:none** doesn't generate any debug information.

###  Minor - Major version
A Java class file holds the Java bytecode for a Java class that can be executed on a Java virtual machine (VM). Encoded at the beginning of a class file is a major and minor version number of the class file format that is used in it. This major.minor number indicates which Java VM can execute this class file. The class file format is typically changed with a new release of Java.
**major version: 54 = Java 10**