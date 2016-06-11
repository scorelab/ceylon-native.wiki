When compile is called :-

* It invoke ceylon/dist/dist/bin/ceylon compile
* It calls in com.redhat.ceylon.compiler.tools.LanguageCompiler
* That parses every ceylon file into a ceylon tree
* LanguageCompiler's superclass calls com.redhat.ceylon.compiler.codegen.CeylonEnter
* CeylonEnter loads compiled java classes and starts building a model (java.lang., ceylon.language., com.redhat.ceylon.compiler.metadata.java.*)
* CeylonEnter invokes the typechecker on the ceylon trees
* The typechecker loads more compiled classes with the help of the model loader
* When transformer com.redhat.ceylon.compiler.codegen.CeylonTransformer is runned on the ceylon trees it produce java trees.
*Java trees are compiled by javac into bytecode.