**Lessons:**
* _17-02-2025_ - [Lesson 01 - Chapter 1 - Introduction and Modern VMs; Class Loader](#lesson-01)
* _21-02-2025_ - [Lesson 02 - Chapter 3.1 - Reflect Intro in Kotlin](#lesson-02)
* _24-02-2025_ - [Lesson 03 - Chapter 3.2 - Reflect in Java; e.g. Logger ](#lesson-03)
* _24-02-2025_ - [Lesson 04 - Chapter 3.3 and 3.4 - Reflect; Annotations; e.g. Object Mapper](#lesson-04)
* _28-02-2025_ - Lesson 05 - Trab 0 - jsonoy - Lab 01
* _28-02-2025_ - Lesson 06 - Trab 0 - jsonoy - Lab 02
* _28-02-2025_ - Lesson 07 - Trab 0 - jsonoy - Lab 03
* _10-03-2025_ - [Lesson 08 - Chapter 4 - Performance testing and Microbenchmarking](#lesson-08)
* _10-03-2025_ - [Lesson 09 - Chapter 3.3 - Minimizing Reflection Usage](#lesson-09)
* _14-03-2025_ - [Lesson 10 - Chapter 3.5 - Reflection of generic types](#lesson-10)
* _18-03-2025_ - [Lesson 11 - Enhance mapFrom(); JMH framework;](#lesson-11)
* _18-03-2025_ - [Lesson 12 - Chapter 2.1 - Java Type System](#lesson-12)
* _21-03-2025_ - [Lesson 13 - Chapter 2.2, 2.3, 2.5 - Abstract and Base Types; Anonymous classes; Function Types](#lesson-13)
* _24-03-2025_ - [Lesson 14 - Object declarations (Chap 2.4.2); Boxing and Unboxing (Chap 2.1.4)](#lesson-14)
* _28-03-2025_ - Lesson 15 - Trab 1 - jdbcRepo - Lab 04
* _28-03-2025_ - Lesson 16 - Trab 1 - jdbcRepo - Lab 05
* _31-03-2025_ - [Lesson 17 - 2.2: Abstract and Base Types (Chap 2.2);](#lesson-17)
* _04-04-2025_ - Lesson 18 - Trab 1 - jdbcRepo - Lab 06
* _04-04-2025_ - Lesson 19 - Trab 1 - jdbcRepo - Lab 07
* _07-04-2023_ - [Lesson 20 -  Bytecode](#lesson-20)
* _11-04-2023_ - [Lesson 21 -  Metaprogramming; Class-File API;](#lesson-21)
* _11-04-2025_ - Lesson 22 - Trab 2 - jdbcRepo - Lab 08
* _14-04-2023_ - [Lesson 23 -  NaiveMapper Dynamic](#lesson-23)
* _14-04-2025_ - Lesson 24 - Trab 2 - jdbcRepo - Lab 09
* _28-04-2025_ - **BLACKOUT**
* _02-05-2025_ - Lesson 25 - Trab 2 - jdbcRepo - Lab 09
* _05-05-2025_ - Lesson 26 - Trab 2 - jdbcRepo - Lab 10
* _05-05-2025_ - Lesson 27 - Trab 2 - jdbcRepo - Lab 11
* _09-05-2025_ - [Lesson 28 - Sequences and Lazy processing](#lesson-28)
* _09-05-2025_ - [Lesson 29 - Generators and `yield` operator](#lesson-29)
* _12-05-2025_ - [Lesson 30 - Exercises Sequences and Generators](#lesson-30)
* _16-05-2025_ - [Lesson 31 - Exercises Sequences and Generators](#lesson-31)
* _19-05-2025_ - [Lesson 32 - Deconstructing yield and Suspend Functions](#lesson-32)
* _19-05-2025_ - Lesson 33 - Trab 3 - jdbcRepo - Lab 12
* _22-05-2025_ - [Lesson 34 - Garbage Collector](#lesson-34)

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



## <a name="lesson-08">Lesson 08 - Chapter 4 - Performance testing and Microbenchmarking</a>

* Benchmark - assess the relative performance
* Benchmark **!=** Unit Tests
* A naif approach - direct measurement, e.g.
  * `measureTimeMillis {  System.out.log(Rectangle(...)) }.also { dur -> println("Logging rectangle takes $dur ms"); }`
* Some Problems: 
  1. IDE (e.g. InteliJ) may induce other overheads.
  1. Mixing domain instantiation (i.e. `Rectangle`) with operation execution `log()`.
  1. First execution includes Jitter overhead and misses optimizations.
  1. IO may be orders of magnitude slower than `log` operation itself
  1. Milliseconds could not be accurate  enough.
  1. `System.currentTimeMillis()` includes a System call with implicit overhead.
  1. Garbage Collector may degrade performance  
  1. Absolute performance analysis Leads to bias
* Minimize side effects: 
  1. Avoid extra tools such as IDE (e.g. InteliJ), gradle, or other => run directly on VM (e.g. `java`)
  1. Remove domain instantiation from operation measurement 
  1. Include **warm-up** => Optimizations may improve performance 
  1. **Avoid IO** => Mocking IO 
  1. Measure the total execution of several iterations rather than several measurements of single executions.
  1. _same as 6._
  1. Run several iterations and discard most divergent results.
  1. **Baseline** => Use a reference comparison to estimate how much we can improve performance.
***
* Comparing performance between a:
  1. Reflection-based `mem.log(Rectangle(...))` 
  1. Baseline ad-hoc `rect.log(mem)`
* Reflection-based approach experiences a **slowdown of around 5x**:
```
Bench Log via Reflect takes  ~300 nanos
Bench Log via baseline takes  ~60 nanos
```

## <a name="lesson-09">Lesson 09 - Chapter 3.3 - Minimizing Reflection Usage</a>

* Comparing performance between a:
  1. Reflection-based `dto.mapTo(Person::class)` 
  1. Baseline ad-hoc `dto.toPerson()`
* Reflection-based approach experiences a **slowdown of around 140x**:
```
Bench Reflect mapTo(Person::class) takes  ~700 nanos
Bench baseline toPerson() takes             ~5 nanos
```
* New `NaiveMapper` that stores information about matching **KProperty** instances.
* Approach: **Look once** for matching properties (1.) and **use many** times copying values (2.):
  1. `val props: Map<KProperty<*>, KMutableProperty<*>?>`
  2. `props.forEach({ (from, to) -> to?.setter?.call(target, from.call(src)) })`
* Comparing performance **improves slowdown of Reflection-based to 34x**:
```
Bench Reflect mapTo(Person::class) takes     ~700 nanos
Bench Reflect NaiveMapper.mapFrom(dto) takes ~170 nanos
Bench baseline toPerson() takes                ~5 nanos
```

## <a name="lesson-10">Lesson 10 - Chapter 3.5 - Reflection of generic types</a>

* Enhance `NaiveMapper`:
  1. The destination properties **can be immutable** and the destination type
     **does not require** a  parameterless constructor
  1. The source and destination properties may have **different types** when
     they are of domain class types.
* `KCallable`:
  * `call(vargars)` - arguments should be passed in the same order as the formal parameters
  of the function.
  * `callBy(Map<KParameter, Any?>)` - the positional order of the arguments is determined by
  the information of each `KParameter`.
***
* To directly reference a `KType`, we use the `typeOf` function:
  * e.g. `func.returnType != typeOf<Unit>()`
* `KType` holds information about nullability and type arguments.
* `KType` properties: `isMarkedNullable`, `arguments`, and `classifier`.
  * `arguments` provide information about the type arguments (i.e. `List<KType>`)
  * `classifier` provides a reference to the associated class (i.e. `KClassifier`).
     * `KClassifier` is the base type of `KClass`


## <a name="lesson-11">Lesson 11 - Enhance mapFrom(); JMH framework;</a>

* Enhance `mapFrom()` to suppress the overhead of type checking:
  * i.e. `if (srcProp.returnType != ctorParam.type) { ... }`
* Check types on mapper initialization and manage 2 different versions of a **property mapper functions** (i.e. `(Any?) -> Any?)`):
  1. If same type - `{ propValue -> propValue }` (identity function)
  2. For different types - `{ propValue ->  propertyMapper.mapFrom(propValue) }`
* Store the **property mapper function** (i.e. `(Any?) -> Any?)`) in the `props` data structure:
  * `props: List<PropInfo>`
  * `class PropInfo(val srcProp: KProperty<*>, val ctorProp: KParameter, val mapPropValue: (Any?) -> Any?)`
* Enhanced `mapFrom`:
```kotlin
fun mapFrom(src: T): R = props
        .associate { (srcProp, ctorParam, mapPropValue) ->
            val propValue = srcProp.call(src)
            ctorParam to mapPropValue(propValue)
        }
        .let { params: Map<KParameter, Any?> ->
            constructor.callBy(params)
        }
```
***
* JMH - Java Microbenchmark Harness.
* Benchmark tests annotated with `@Benchmark`.
* [JMH Gradle Plugin](https://github.com/melix/jmh-gradle-plugin)
* `gradlew jmhJar`
* `java -jar <path to JAR> -f 1 -wi 4 -i 4 -w 2 -r 2 -tu ms`:
  * `-f` - forks
  * `-wi` - warm-up iterations
  * `-i` - iterations
  * `-w` - each warm-up iteration duration
  * `-r` - each iteration duration
  * `-tu` - time unit

## <a name="lesson-12">Lesson 12 - Chapter 2.1 - Java Type System</a>

* _Type System_ - Set of **rules** and principles that specify how types are **defined** and **behave**.
* Two kinds of types: **Primitive** and **Reference** types.
* Classes have **Members**
* **Members** may be: _Fields_ or _Methods_.
* There are **NO properties** in Java Type System.
* Using `javap -p Rectangle.class` to inspect **metadata**
* The **fully qualified name** of a class includes its _package name_.
* **Constructor** is a method with the name `<init>` returning void.
***
* Member access syntax: `Receiver.Member`.
* The **Receiver** is the target of the member access and it is a **Type** (for static members) or an **Object** (for non-static/instance members).
* JOL - _Java Object Layout_:
  * `java -cp .;jol-cli-0.17-full.jar org.openjdk.jol.Main estimates <classqualifiedname>`
  * (linux replace `;` by `:` on `-cp` (_classpath_))
* **Object header** = **mark word** (used for hash, locks, GC, etc) + **class word** (class-specific metadata).
* Fields alignment, reorder and padding gap.

## <a name="lesson-13">Lesson 13 - Chapter 2.2, 2.3, 2.5 - Abstract and Base Types; Anonymous classes; Function Types</a>

* Nested Types
* Abstract and Base Types
* Anonymous classes
* Function Types

## <a name="lesson-14">Lesson 14 - Object declarations (Chap 2.4.2); Boxing and Unboxing (Chap 2.1.4)</a>

* Singleton design pattern
* `object` keyword:
  * private constructor
  * Singleton instance in static INSTANCE field;
* Static initializer: initializes static fields (i.e. `<cinit>()`)
* **companion object** -  specific type of object declaration associated with its owner class.
***
* **Boxing and Unboxing**.
* Categories of Types: 
  * **Value Types** (e.g. Primitive types, e.g. Java `int`, `long`, `double`,...)
  * **Reference Types** (e.g. `class`, `interface`,...)
* Values \<_versus_\> Objects (in Heap);
* Primitive `<versus>` Reference types
* `int`, `long`, `double`, ... `<versus>` `Integer`, `Long`, `Double`, ...
* [_Autoboxing_](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html) is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes.
* _unboxing_ - converting an object of a wrapper type (e.g. `Integer`) to its corresponding primitive (`int`) value is called .
* Primitive `<->` Reference: _boxing_ or _unboxing_:
  * There is no specific JVM bytecode for these conversions.
  * Supported in JVM through auxiliary functions (i.e. `valueOf()` and `<type>Value()`)
    of _Wrapper_ classes.
* Primitive Type `->` Reference: _boxing_ through `<Wrapper Type>.valueOf(primitive)`
  * e.g. `fun boxing(nr: Int) : Any { return nr }`
* Reference Type `->` Primitive: _unboxing_ through `<Wrapper>.<primitive>Value()`
  * e.g. `fun unboxing(nr: Int?) : Int { return nr ?: throw Exception("Null not supported for primitive Int!") }`
***
|Types|Java|Kotlin|
|----|----|---|
|Value|`int`, `long`, `double`, ...| `Int`, `Long`, `Double`, ...|
|Reference|`Integer`, `Long`, `Double`, ...| `Int?`, `Long?`, `Double?`, ...|

## <a name="lesson-17">Lesson 17 - 2.2: Abstract and Base Types (Chap 2.2);</a>

* Names **collision** and Member access ambiguity
* Methods call **resolution**: Fields, Methods, and Virtual Methods.
* **Override**.

|Methods|Kotlin|Java|
|--|--|--|
|**Static** Dispatch <br> i.e. _type of the receiver_ | - | `final` <br> `static` |
|**Dynamic** Dispatch <br> i.e. _type of the object_ | `open` <br> `abstract` | `abstract` |

***
**Homework**
* Consider the following definition of types A, B, C, and I. Given the use of those types in `main`, answer the following questions:
  1. Predict the output of the execution of the `main` function.
  2. What are the differences in resulting output if we remove the `final` keyword from `virtualFoo` in class B?
  3. Keeping the definition of types A, B, C, and I as it is, what would be the result of adding the following implementation in class C:
     * `public void virtualFoo() { out.println("C"); }`
  4. Provide an equivalent implementation in Kotlin for types A, B, C, and I, with only the method `virtualFoo` to achieve the same result as in question 1. Do not include the static method `foo`.

<table>
<tr>
<td>

```java
interface I { void virtualFoo(); }
class A {
    public static void foo() { out.println("A"); }
    public void virtualFoo(){ out.println("A"); }
}
class B extends A implements I {
    public static void foo() { out.println("B"); }
    public final void virtualFoo(){ out.println("B"); }
}
class C extends B {
    public static void foo(){ out.println("C"); }
}
```

</td>
<td>

```java
public static void main(String[] args) {
    final C c = new C();
    final A a = c;
    final B b = c;
    final I i = c;
    a.foo();
    a.virtualFoo();
    b.foo();
    b.virtualFoo();
    c.foo();
    c.virtualFoo();
    i.virtualFoo();       
}
```

</td>
</tr>
</table>

## <a name="lesson-20">Lesson 20 - bytecode (Chap 5);</a>

* Evaluations Stack
* Local variables and Arguments
* Constant Pool
* 16-bit index into the constant pool
* Load and store opcodes
* Shortcut opcode forms
* Arithmetic
* Execution Flow
* **Reference Types** are _instantiated_ in bytecode with:
  * `new` - _Allocates_ storage on Heap, initializes space and the object's header, and returns the reference to newbie object.
  * `invokespecial` - Call to class `<init>` method (corresponding to constructor).
* Instantiating a refence type, e.g. `Student(765134, "Ze Manel")` may produce in bytecode:
```
new           #8   // class Student
dup                // duplicates the value on top of the stack
...                // One load (push) for each parameter of <init> (constructor)
invokespecial #14  // Method Student."<init>"
```
* `invokestatic` - no `this` required
* `invokespecial` - static dispatch (i.e. non polymorphic)
* `invokevirtual` - dynamic dispatch (i.e. polymorphic)
* `invokeinterface` - dynamic dispatch (i.e. polymorphic) for interface methods
***
**Homework**
1. Run `java Foo` in the `lesson20-TPC` folder and observe the output.  
2. Write the Java equivalent of the `bar` function defined in `Foo.class` from `lesson20-TPC`.  
3. Test your implementation with the arguments `12` and `19` to ensure it produces the same output as in step 1.

## <a name="lesson-21">Lesson 21 -  Metaprogramming; Class-File API;</a>

```mermaid
---
config:
  theme: mc
  look: classic
  layout: dagre
---
classDiagram
direction LR
    class ClassFile {
        of() ClassFile
        build(ClassDesc, Consumer~ClassBuilder~) byte[]
    }
    class ClassBuilder {
        withFlags(int)
        withField(String, ClassDesc, int, Consumer~FieldBuilder~)
        withMethod(String, MethodTypeDesc, int, Consumer~MethodBuilder~)

    }
    class MethodBuilder {
        withCode(Consumer~CodeBuilder~)
    }
    ClassFile ..> ClassBuilder
    ClassBuilder ..> FieldBuilder
    ClassBuilder ..> MethodBuilder  
```

## <a name="lesson-23">Lesson 23 -  NaiveMapper Dynamic</a>

* New Dynamic Mapper that suppresses Reflect on:
  1. Getting properties from source object
  2. Instantiating the target class
* Common base interface for `NaiveMapper` and Dynamic Mappers:
  * `interface Mapper<T> { fun mapFrom(source: Any): T }`
* **NOTE**:
  * There is a **single** `NaiveMapper` class using Reflect
  * There are **different** Mapper classes dynamically generated for each pair `srcKlass to destKlass`
* Each Dynamic Mapper has a different implementation of `mapFrom`.
***
Java Reflect `<interop>` Kotlin Reflect:
* Annotation `@JvmOverloads` -- Instructs the Kotlin compiler to generate overloads for a function that substitute default parameter values.
* `javac -parameters` - Generates metadata for reflection on method parameters.
  * Gradle : `tasks.compileKotlin { kotlinOptions { javaParameters = true } }`


## <a name="lesson-28">Lesson 28 - Sequences</a>

* [**Collection Pipeline**](https://martinfowler.com/articles/collection-pipeline/) -
  "_organize some computation as a sequence of operations which compose by taking
  a collection as output of one operation and feeding it into the next._"
* Advantages: 
  * Composability
  * Expressivity/Readability
  * Extensibility
* Alternative pipelines idioms:
  * e.g. **method chaining**: 
    * `students.filter(...).map(...).distinct(...).count()`
  * e.g. **nested function**:
    * `(count(remove-duplicates(mapcar #'map-function(remove-if-not ...))))`
* Collection pipeline: 
  * `Data Source` `-->` `Intermediate Operation*` `-->` `Terminal Operation`
  * May have many _intermediate operations_.
  * After the _terminal operation_ we cannot chain any  intermediate operation.
* May distinguish by:
  * **Idiom** of combining functions: _method chain_ versus _nested functions_
  * API methods **names**: e.g. `filter`, `drop`, `reduce`, etc versus `where`, `skip`, `fold`, etc (in Dart)
  * **Eager** versus **Lazy**, e.g. JavaScript **Array** methods versus Java `java.util.stream`
***
* **Query Example**: `Distinct weather descriptions in rainy days`.
```kotlin
weatherData
  .map { it.weatherDesc }
  .filter { it.lowercase().contains("rain") }
  .distinct()
```
```kotlin
weatherData
  .filter { it.weatherDesc.lowercase().contains("rain") }
  .map { it.weatherDesc }
  .distinct()
```
* The **order** of _intermediate operations_ in the pipeline `=>` may **impact the total number of iterations**.
* Custom implementation of an equivalent `eagerMap` and `eagerFilter`.
***
* Kotlin 2 distinct APIs for _collections pipeline_: `Iterable` _versus_ `Sequence`
* `Iterable` and Collections are _eager_ with **horizontal** processing
* `Sequence` should be _lazy_ with **vertical** processing and **can be** infinite.
* **Marble diagrams**:
  * **Time/Data is horizontally** from left to right.
  * **Operations flow vertically**, representing the sequence of operations applied to the data stream
* Implementing `lazyMap` equivalent to the **lazy** version of `map`
* Explicit implementation of interface `Iterator`for `lazyMap`
***
* Homework:
  * Implement `lazyDistinct`.
    * Explicit implementation of interface `Iterator`for `lazyDistinct`

## <a name="lesson-29">Lesson 29 - Generators and `yield` operator</a>

* [Generator](https://en.wikipedia.org/wiki/Generator_(computer_programming)):
  * Like a function, but  **instead** of returning a _single value_,  it produces a _sequence of values_.
  * Uses the `yield` keyword to return the next item in the sequence to the caller.
  * Computation is **suspended** at `yield` and **resumed** when the caller requests the next item (`next()`).
* A generator **can remain suspended indefinitely** without being resumed from its caller.
* [`sequence`](https://kotlinlang.org/docs/sequences.html#from-chunks) - Builds a Sequence lazily _yielding_ values one by one.
* `suspend fun yield(value: T)` - Yields a value to the `Iterator` being built and **suspends** until the next value is requested.
***
Homework -- **Exercises with lazy sequences:**
  1. Implementing alternative `suspendDistinct` in 4 lines using the yield.
  1. `fun <T> Sequence<T>.lazyConcat(other: Sequence<T>): Sequence<T>` with explicit implementation of interface `Iterator`
  1. `fun <T> Sequence<T>.suspendConcat(other: Sequence<T>): Sequence<T>` using `yield`
  1. `fun <T : Any?> Sequence<T>.collapse(): Sequence<T>` - merges series of adjacent elements

## <a name="lesson-30">Lesson 30 - Exercises Sequences and Generators</a>

* Exercises Sequences and Generators

## <a name="lesson-31">Lesson 31 - Exercises Sequences and Generators</a>

* Write an extension function `suspZip` for `Sequence<T>` that combines the receiver sequence with another sequence (`other`) into a new `Sequence<V>`. 
* The combination must be done element-wise using the provided `transform` function.

```kotlin
fun <T, R, V> Sequence<T>.suspZip(
    other: Sequence<R>,
    transform: (a: T, b: R) -> V
): Sequence<V>
```

* The resulting sequence must be **lazy** (like `zip`) and should **terminate when either input sequence runs out of elements**.
* The function should not materialize the sequences in memory (i.e. do not convert to lists/arrays).
* This function is **not suspendable**, despite the name

```kotlin
val numbers = sequenceOf(1, 2, 3)
val letters = sequenceOf("a", "b", "c", "d")

val zipped = numbers.suspZip(letters) { num, letter -> "$num-$letter" }
println(zipped.toList()) // Output: [1-a, 2-b, 3-c]
```

## <a name="lesson-32">Lesson 32 - Deconstructing yield and Suspend Functions</a>

* `Continuation<T>`
* `resumeWith(result: Result<Unit>)`
* Suspension points and State Machine
* Example cast `fetchSuspend(String)` in `fetchCps(url: String, onComplete: Continuation<String>): Any` 
* Example cast `fetchCps(url: String, onComplete: Continuation<String>): Any` to:
  * `suspend (String) -> String`


## <a name="lesson-34">Lesson 34 - Garbage Collector</a>

* Local values in Stack `<versus>` Objects in Heap.
* Local variables managed on stack \<_versus_\> Objects managed on Heap by _Garbage Collector_
  * _Stack frame_ on function's execution => cleaned on function completion, including local variables.
  * Unreachable objects are candidates for _Garbage Collector_
* [_Garbage Collection_](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t2) - "_process of looking at **heap memory**, identifying which objects are **in use** and which are not, and deleting the **unused** objects._"
* Unused object, or _unreferenced_ object.
* In use object, or a _referenced_ object:
  * "_some part of your program still maintains a pointer to that object._"
  * Referenced by a _root_ or belongs to a graph with a _root_ reference.
  * _root reference_: 
    * _Local_ variables - stored in the stack of a thread.
    * _Static_ variables - belong to  the class type stored in _permanent_ generation.
* GC basic process: 1. _Marking_ and 2. _Deletion_.
* _Deletion_ approaches:
  * Normal Deletion => holds a list to free spaces. !! memory allocation slower !!
  *  Deletion with _Compacting_ => move referenced objects together ++ makes new memory allocation faster !!! longer garbage collection time !!!
* _Generational Garbage Collection_:
  * Most objects are short lived => GC is more effective in younger generations.
  * Enhance the performance
* [JVM Generations](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t3):
  * _Young Generation_ is where all new objects are allocated and aged.
  * _Old Generation_ is used to store long surviving objects.
  * _Permanent generation_ contains metadata, classes and methods.
* "_Stop the World_" events:
  * _minor garbage collection_ - collects the _young generation_.
  * _major garbage collection_ - collects the _old generation_.
* _Young Generation_ process: Eden, Survivor Space 0 and Survivor Space 1.

## <a name="lesson-36">Lesson 36 - Closeable</a>

* [The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
* A _resource_ is an object that must be _closed_ after use.
* [Kotlin `use{}` extension](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html)
***
* [Finalization](https://www.oracle.com/technical-resources/articles/javase/finalization.html) - used to reclaim **_native resources_** associated with an object.
* Lifetime of a _finalizable_ object: 
  1. created
  2. unreachable 
  3. added to _finalization queue_ 
  4. _finalized_ (_closed_)
  5. GC deleted
* Finalization can delay the GC
* [Avoid Memory-Retention Problems When Subclassing](https://www.oracle.com/technical-resources/articles/javase/finalization.html)

## <a name="lesson-37">Lesson 37 - Cleaner</a>

* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
   * `public Cleanable register(Object obj, Runnable action)` - Registers an object and a cleaning action, i.e. `Runnable`
   * `Cleanable` has a single method `clean()` that runs the cleaning action and unregisters the cleanable.
* Explicitly invoke the `clean()` method when the object is closed or no longer needed.
* If the close() method is not called, the cleaning action is called by the Cleaner.