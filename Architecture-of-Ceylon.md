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