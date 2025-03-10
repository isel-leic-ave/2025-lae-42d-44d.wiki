**Lessons:**
* _17-02-2025_ - [Lesson 01 - Introduction and Modern VMs; Class Loader](#lesson-01)
* _21-02-2025_ - [Lesson 02 - Reflect Intro in Kotlin](#lesson-02)
* _24-02-2025_ - [Lesson 03 - Reflect in Java; e.g. Logger](#lesson-03)
* _24-02-2025_ - [Lesson 04 - Reflect; Annotations; e.g. Object Mapper](#lesson-04)
* _28-02-2025_ - Lesson 05 - Trab 0 - jsonoy - Lab 01
* _28-02-2025_ - Lesson 06 - Trab 0 - jsonoy - Lab 02
* _28-02-2025_ - Lesson 07 - Trab 0 - jsonoy - Lab 03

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

## <a name="lesson-03">Lesson 03 - Reflect in Java; Logger;</a>

* Java Reflect API;
* Simple Logger both using Kotlin and Java Reflect API;

## <a name="lesson-04">Lesson 04 - Reflect; Annotations; e.g. Object Mapper</a>

* `NaiveMapper`, takes inspiration from libraries like `AutoMapper` or `MapStruct`:
  * Simplify the process of mapping data between objects of different types by
    copying values from properties of one object to corresponding properties of
    another object.
  * Offers an extension function like `Any.mapTo(dest: KClass<*>): Any `
* 1st version - through mutable properties (i.e. `KMutableProperty`):
  * The destination type must have a parameterless constructor
  * The source and destination properties share the *same name and type*
  * The destination properties are *mutable*
* 2nd version - Match properties with different name.
***
* **Annotations** in the JVM are a **form of metadata** that can be added to Java classes, methods, fields, and other program elements.
* **Annotations** are **strongly typed**
* Each annotation inherits from `java.lang.annotation.Annotation`
* E.g. JUnit annotation `@Test` corresponds to the following type:
```java
public interface org.junit.Test extends java.lang.annotation.Annotation{...}
```
* Kotlin Reflect API on annotations:
  * `annotations: List<Annotation>`
  * `findAnnotation<T>(): T`
  * `hasAnnotation<T>(): Bool`
* When a Kotlin member generates multiple Java members, there are multiple potential locations.
* Use **site target** to explicitly specify the destination location within the metadata:
  * e.g. `@property:MapProp("from") val country: String`
* Specify the allowed elements with the `@Target` annotation.
* Enhance `NaiveMapper` to map properties to parameters with different name through the annotation `@Match`



