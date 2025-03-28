![rewrite-java](https://github.com/user-attachments/assets/b74f6f3c-0e76-4793-91cc-7924cad8b9d5)

`ReloadableJava17Parser.parseInputsToCompilerAst()` uses `com.sun.tools.javac.main.JavaCompiler.parseFiles()` to produce `JCCompilationUnit`. Not relying on antlr.