## Compiling Java Code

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

```
javap -v -p target/classes/pbouda/bytecode/PrintInspection.class
Classfile /Users/pbouda/IdeaProjects/bytecode-inspection/target/classes/pbouda/bytecode/PrintInspection.class
  Last modified Jul 29, 2018; size 700 bytes
  MD5 checksum a396f0e3b97c2edf6a010296dff63ae9
  Compiled from "PrintInspection.java"
public class pbouda.bytecode.PrintInspection
  minor version: 0
  major version: 54
  flags: (0x0021) ACC_PUBLIC, ACC_SUPER
  this_class: #6                          // pbouda/bytecode/PrintInspection
  super_class: #7                         // java/lang/Object
  interfaces: 0, fields: 0, methods: 3, attributes: 1
Constant pool:
   #1 = Methodref          #7.#25         // java/lang/Object."<init>":()V
   #2 = String             #26            // Print Something
   #3 = Methodref          #6.#27         // pbouda/bytecode/PrintInspection.print:(Ljava/lang/String;)V
   #4 = Fieldref           #28.#29        // java/lang/System.out:Ljava/io/PrintStream;
   #5 = Methodref          #30.#31        // java/io/PrintStream.println:(Ljava/lang/String;)V
   #6 = Class              #32            // pbouda/bytecode/PrintInspection
   #7 = Class              #33            // java/lang/Object
   #8 = Utf8               <init>
   #9 = Utf8               ()V
  #10 = Utf8               Code
  #11 = Utf8               LineNumberTable
  #12 = Utf8               LocalVariableTable
  #13 = Utf8               this
  #14 = Utf8               Lpbouda/bytecode/PrintInspection;
  #15 = Utf8               main
  #16 = Utf8               ([Ljava/lang/String;)V
  #17 = Utf8               args
  #18 = Utf8               [Ljava/lang/String;
  #19 = Utf8               print
  #20 = Utf8               (Ljava/lang/String;)V
  #21 = Utf8               statement
  #22 = Utf8               Ljava/lang/String;
  #23 = Utf8               SourceFile
  #24 = Utf8               PrintInspection.java
  #25 = NameAndType        #8:#9          // "<init>":()V
  #26 = Utf8               Print Something
  #27 = NameAndType        #19:#20        // print:(Ljava/lang/String;)V
  #28 = Class              #34            // java/lang/System
  #29 = NameAndType        #35:#36        // out:Ljava/io/PrintStream;
  #30 = Class              #37            // java/io/PrintStream
  #31 = NameAndType        #38:#20        // println:(Ljava/lang/String;)V
  #32 = Utf8               pbouda/bytecode/PrintInspection
  #33 = Utf8               java/lang/Object
  #34 = Utf8               java/lang/System
  #35 = Utf8               out
  #36 = Utf8               Ljava/io/PrintStream;
  #37 = Utf8               java/io/PrintStream
  #38 = Utf8               println
{
  public pbouda.bytecode.PrintInspection();
    descriptor: ()V
    flags: (0x0001) ACC_PUBLIC
    Code:
      stack=1, locals=1, args_size=1
         0: aload_0
         1: invokespecial #1                  // Method java/lang/Object."<init>":()V
         4: return
      LineNumberTable:
        line 3: 0
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       5     0  this   Lpbouda/bytecode/PrintInspection;

  public static void main(java.lang.String[]);
    descriptor: ([Ljava/lang/String;)V
    flags: (0x0009) ACC_PUBLIC, ACC_STATIC
    Code:
      stack=1, locals=1, args_size=1
         0: ldc           #2                  // String Print Something
         2: invokestatic  #3                  // Method print:(Ljava/lang/String;)V
         5: return
      LineNumberTable:
        line 6: 0
        line 7: 5
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       6     0  args   [Ljava/lang/String;

  private static void print(java.lang.String);
    descriptor: (Ljava/lang/String;)V
    flags: (0x000a) ACC_PRIVATE, ACC_STATIC
    Code:
      stack=2, locals=1, args_size=1
         0: getstatic     #4                  // Field java/lang/System.out:Ljava/io/PrintStream;
         3: aload_0
         4: invokevirtual #5                  // Method java/io/PrintStream.println:(Ljava/lang/String;)V
         7: return
      LineNumberTable:
        line 10: 0
        line 11: 7
      LocalVariableTable:
        Start  Length  Slot  Name   Signature
            0       8     0 statement   Ljava/lang/String;
}
SourceFile: "PrintInspection.java"
```