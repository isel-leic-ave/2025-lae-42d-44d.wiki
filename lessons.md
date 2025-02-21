**Lessons:**
* _17-02-2025_ - [Lesson 01 - Introduction and Modern VMs; Class Loader](#lesson-01)
* _21-02-2025_ - [Lesson 02 - Reflect Intro](#lesson-02)

***

## <a name="lesson-01">Lesson 01 - Introduction and Modern VMs; Class Loader</a>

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

## <a name="lesson-02">Lesson 02 - Reflect Intro</a>

* **Reflection**  _object oriented_ API for _metadata_
* **Reflection** `--->` _metadata_ `--->` **Type System**
* **Type System**: _types have members_
* **Kotlin Reflection API**: `KClass` `----->*` `KCallable`
  * An instance of `KClass` may represent a **type** in Kotlin.
  * An instance of `KCallable` may represent a **member** in Kotlin.
* `KCallable` base type of `KFunction` and `KProperty`
* `KProperty` and `KMutableProperty`
* `KCallable` `----->*` `KParameter`
* `KFunction` properties: `name`, `type`, `parameters` and `instanceParameter`.
* `KParameter` property `kind`: `INSTANCE` versus `EXTENSION_RECEIVER`
* `KParameter` property `isOptional`
* `KClass`::`createInstance()`
* `KFunction`::`call()`

<a href="http://yuml.me/isel/preview/kotlin-reflect"><img src="https://yuml.me/isel/kotlin-reflect.svg"></a>
