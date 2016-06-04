## Architecture of Ceylon

###  Type checker
<br>
Includes.
<br>
* an ANTLR-based lexer/parser,
* a typesafe syntax tree for the Ceylon language,
* a model of the types encountered in the code, and
* a type analysis engine<br>

### Compiler.
<br> Compiler calls the type checker when it needed the syntax tree for compilation.This transform the Ceylon syntax tree that is produced by the typechecker to a Java syntax tree that is understood by javac.

<br>These are the various major parts of the Ceylon compiler.

* Runner commands (for now a few batch/shell scripts in ceylon/compiler-java/bin to start the compiler)
* Parser (part of the ceylon/typechecker component, translates ceylon source into a ceylon tree)
* Type checker (part of the ceylon/typechecker component, checks a ceylon tree and builds its model)
* Model (part of the ceylon/model component, represents meta information about ceylon declarations and types)
* Transformer (translates a ceylon tree and model into a java tree)
* Model loader (translates compiled java and ceylon class files into a ceylon model)
* Javac (does all the rest, including type checking java source, loading class files and turning java trees into bytecode)
* Runtime (copy of the ceylon/typechecker runtime but coded in Java so we can use it without requiring the compiler to support all the features of the runtime)

<br>
The ceylon compiler is an extension of the Javac compiler, which handles both .java and .ceylon file

### Launcher and module run time.
<br>Ceylon Launcher starts java and invoke module runtime.It has the dependencies over Ceylon language module,
Ceylon module resolver jar,Ceylon runtime jar, and JBoss Modules jar.

### Documentation compiler.
<br>
The documentation compiler takes as its input the model produced by the typechecker. It's job is to produce HTML documentation.

### Language module.
<br>
The language module is found in the ceylon.language repository. The language module is special, because it contains types that are used by the compiler to compile other code. Therefore, the language module itself can't be compiled, you would need to compile the language module first, before you could compile the language module.

Furthermore, in order to achieve acceptable performance, the language module needs to take advantage of hand-written Java code.

Therefore, considering the Javascript backend, there are three implementations of the language module:

* an incomplete implementation in Ceylon,
* a complete implementation in Javascript, and
* a complete implementation in Java.

The language module for the JVM also contains several annotations which are used by the Ceylon compiler at compile time to reverse engineer the model from precompiled Ceylon code in a module archive.