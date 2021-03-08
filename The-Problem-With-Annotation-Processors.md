For reasons unknown, broaching the subject of annotation processors seem to elicit some primordial fear. People tend to associate annotation processing with not borderline witchcraft and sorcery perform-able only by most adept of basement wizards. It doesn't have to be that way. Annotation processing doesn't have to be the big scary monster hiding under the bed. 

No doubt, problems with annotation processing _do_ exist, but so _do_ solutions to those problems. In particular, one problem that stands out is the difficulty in unit testing annotation processors. A problem that elementary tackles heads on.

## What's this Annotation Processing Thingamajig?
For the uninitiated, an annotation processor is similar to a compiler plug-in. Like it's namesake, it can be called by the compiler to _process_ annotations, i.e. `@Nullable` during the compilation. Said _process_ covers an extremely broad and vague expanse. Everything from simple value validation to a full-blown pluggable type system like the [checker-framework](https://github.com/typetools/checker-framework). Your simple `@Builder` annotation builder to full-blown dependency injection via code generation like [Dagger](https://github.com/google/dagger). 

Post Java 9, it resides inside the [`java.compiler`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/module-summary.html) module. Inside annotation processors lies the land of [`Element`s](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/element/package-summary.html) and [`TypeMirror`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/type/package-summary.html)s; counterparts to the reflection framework found in Javaland. `Element`s represent syntactical constructs such as methods, arrays etc. while `TypeMirror`s represent, well, types such as  reference types (classes) and primitives but I digress.

## Why So Difficult?
So what makes testing annotation processing so difficult? In my opinion, everything about the annotation processing environment. It's certainly not the fault of the designers behind the annotation processors. Just the annotation environment being unavailable outside of a compiler. Without a proper annotation processing environment, testing one the _normal_ way is a lost cause.

Ironically, it is the good design of the [`java.compiler`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/module-summary.html) module which rely on abstract types and interfaces that is it's achille's heel. With abstract types and interface, it is difficult to reason about intended behaviour. Since most types are abstract and it is difficult to reason about intended behaviour, it is even more difficult to create proper stubs for said abstract types.

We can't just _"peek definition"_ inside our IDEs to view the implementation either since there _is no_ implementation. We can view the source code of the compiler, but that alone is tedious enough to put off most people. We can read the language specification to better understand the language model, but I find most people will cry witchcraft and sorcery.

What if I now told you that it didn't have to be so hard? That it _could_ all have been avoided? Emphasis on _could_, if only [JEP 119: javax.lang.model Implementation Backed by Core Reflection](https://openjdk.java.net/jeps/119) had shipped with Java 8 instead of crashing and burning. Great, now I'm annoyed.










<-- Old Content -->


#### A Brief History

This article details the motivations behind the elementary library. Before delving further into our motivations, we will like to paint the background in which elementary was first conceived. Besides elementary, I also maintain Chimera, a code generation tool for commands in Spigot that precedes elementary by a few years. This code generation tool relies heavily on annotation processing. It contains many different kinds of annotation processors, ranging from those that perform compile-time checks on the structure and signature of annotation values and targets to those that churn out Java code. 

As time drew on and the project grew in size, it became increasingly clear that testing the project was becoming exponentially more difficult and painful to unit test. It deteriorated to the point that I loathed testing the project. I personally remember dreading having to write a unit test for that project due to how tedious and repetitive it was. That wasn't healthy for the project and I. Fortunately, it was that same pain triggered the start of my quest to (hopefully) improve the developer's quality of life working with annotation processors.

#### The problem with annotation processors

Annotation processing is hard to test. Period. This is due to the entire annotation processing environment, i.e. `javax.lang.model.*` being unavailable except during Java compilation. In fact, most of the `javax.lang.model.*` related packages consists exclusively of interfaces with no concrete implementation. On a similar note, should [JEP 119: javax.lang.model Implementation Backed by Core Reflection](https://openjdk.java.net/jeps/119) have been released with JDK 8, this will have had been a non-problem. There does not seem to be much progress but fingers crossed nevertheless.

Unfortunately, I could not afford to just cross my fingers and wait for the issues to magically resolve themselves. The issues with testing still persisted. From what we gathered, the solutions fell into two categories, either mock/re-implement the entire annotation processing environment or somehow obtain an annotation processing environment outside the bounds of Java compilation. Both had its own hurdles to overcome, but I ultimately elected to smuggle an annotation processing environment outside the Java compiler.

A problem bigger than testing annotation processors is mocking/re-implementing the environment. Until I started using elementary, all the types and elements were manually mocked which was tedious and the exact reason why I started loathing testing in the first place, so that was thrown out of the window pretty quickly. In regards to re-implementing the environment, it boiled down to trust, or a lack thereof. Only a few seemingly unmaintained proof-of-concept re-implementations existed. How can I trust those implementations to behave exactly the same as the actual environment? If anything, having a wrongly re-implemented environment is even worse than none. Furthermore, the specifications behind the behaviour of `javax.lang.model.*` related packages is anything but trivial (it's pretty much the specifications for the Java language). Furthermore, re-implementing the environment is prone to breakage when new language features, i.e records are released. This ruled out mocking/re-implementing the environment.

#### Limitations of Google's compile-testing

The only viable option left was to smuggle an annotation processing environment outside a compiler. From trawling the web, I found a hidden gem that was Google's [compile-testing](https://github.com/google/compile-testing). While the project did support using an actual annotation processing environment in unit tests, it felt a little lackluster and limited. This is not to say that the project was "bad" by any means, our objectives and priorities were just different. Compile-testing's focus was on compilation testing and not annotation processing. In fact, most of elementary is based on compile-testing. 

I decided to create elementary to address the following:
* Lack of JUnit 5 support - annotation processing utilities are bundled in a JUnit 4 `@Rule`
* Legacy Java 8 support - Java 9's module system contained breaking changes that led to reflection being (ab)used
* Poor quality of life - the annotation processing utilities could be better

One of the many quality of life issues is the scope limitation of the annotation processing environment to test methods. This prevents fields in the test class from being initialized and counter-intuitive as doing so will cause an exception to be thrown. Another deal-breaker is the lack of methods to retrieve elements being processed.
```java
class UnderTest {
  @Rule
  CompilationRule rule = new CompilationRule();
  Types types = rule.getTypes(); // Throws an exception
  TypeMirror expected = ... // Initialize expected using types

  @Test
  void test() {
    // Do something with expected here
  }
}
```





