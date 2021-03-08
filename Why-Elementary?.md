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





