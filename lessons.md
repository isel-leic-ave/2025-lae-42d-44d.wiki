**Lessons:**
* _17-02-2024_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _21-02-2024_ - [Lesson 02 - Class Loader, Classpath and Interoperability](#aula-02)

***

## <a name="aula-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `javac`, `javap`, `kotlinc`, JDK 21 and `gradle`.
* Program outline in 3 parts:
  1. Java Type System and Reflection;
  2. Metaprogramming and Performance;
  3. Lazy processing.
* Project in 3 parts according to program outline.
* _Managed Runtime_ or _Execution Environment_ or informally _virtual machine_ (VM) or _runtime_.
* _Execution Environment_ includes:
  * Compiler,
  * Programming languages,
  * Standard libraries,
  * Dependency manager (e.g. gradle, maven)
  * Central Repository (e.g. Maven Central Repository, Nuget, NPM, etc)
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* JVM runs `.class` files with **bytecode**
* JVM translates **bytecode** to machine code (e.g. IA-32, AMD64, etc depending of the CPU) 
* In Javascript ecosystem modules are deployed in source code i.e. Javascript.
* Distinguish between Programming Language `<versus>` VM
***
* `.class` = Unit of SW distribution in JVM 
* One file `.class` for each _class_ definition
* Class Loader
* Delayed Loading
* Just-in-time Compiler

