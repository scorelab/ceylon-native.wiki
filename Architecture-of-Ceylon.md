## Architecture of Ceylon

### * Type checker

### * Compiler.
<br> Compiler calls the type checker when it needed the syntax tree for compilation.This transform the Ceylon syntax tree that is produced by the typechecker to a Java syntax tree that is understood by javac.

### * Launcher and module run time.
<br>Ceylon Launcher starts java and invoke module runtime.It has the dependencies over Ceylon language module,
Ceylon module resolver jar,Ceylon runtime jar, and JBoss Modules jar.

### * Documentation compiler.

### * Language module.