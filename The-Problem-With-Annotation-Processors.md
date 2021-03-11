For reasons unknown, broaching the subject of annotation processors seem to elicit some primordial fear. People tend to associate annotation processing with borderline witchcraft and sorcery performable only by most adept of basement wizards. It doesn't have to be that way. Annotation processing doesn't have to be the big scary monster hiding under the bed. 

No doubt, problems with annotation processing _do_ exist, but so _do_ solutions to those problems. One problem that stands out in particular, is the difficulty in unit testing annotation processors. A problem that elementary tackles.

## What's this Annotation Processing Thingamajig?
For the uninitiated, an annotation processor is similar to a compiler plug-in. Like it's namesake, it can be called by the compiler to _process_ annotations, i.e. `@Nullable` during compilation. Said _process_ covers an extremely broad and vague expanse. Everything from simple value validation to a full-blown pluggable type system like the [checker-framework](https://github.com/typetools/checker-framework). Your simple `@Builder` annotation builder to full-blown dependency injection via code generation like [Dagger](https://github.com/google/dagger). 

Post Java 9, it resides inside the [`java.compiler`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/module-summary.html) module. Inside an annotation processor lies the fabled domain of [`Element`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/element/package-summary.html)s and [`TypeMirror`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/type/package-summary.html)s; counterparts to the reflection framework found in Javaland. `Element`s represent syntactical constructs such as methods, arrays etc. while `TypeMirror`s represent, well, types such as reference types (classes) and primitives but I digress.

## Why So Difficult?
So what makes testing annotation processing so difficult? In my opinion, everything about the annotation processing environment. I’m not claiming that the environment is some evil grotesque being, it’s actually surprisingly well-designed. The problem lies squarely with the unavailability of the environment outside the compiler. Without an environment, testing an annotation processor is a lost cause.

A good drinking game is taking a shot for each method call in an annotation processor that requires an annotation processing environment.
```java
import com.karuslabs.utilitary.Logger;
import com.karuslabs.utilitary.type.TypeMirrors;

import java.util.Set;
import javax.annotation.processing.AbstractProcessor;
import javax.annotation.processing.ProcessingEnvironment;
import javax.annotation.processing.RoundEnvironment;
import javax.lang.model.element.TypeElement;
import javax.lang.model.element.VariableElement;
import javax.lang.model.util.Elements;

class StringFieldLint extends AbstractProcessor {
    Elements elements;
    TypeMirrors types;
    Logger logger;    

    @Override
    public void init(ProcessingEnvironment environment) {
        super.init(environment);
        elements = environment.getElementUtils(); // (1)
        types = new TypeMirrors(elements, environment.getTypeUtils()); // (2)
        logger = new Logger(environment.getMessager()); // (3)
    }
    
    @Override
    public boolean process(Set<? extends TypeElement> set, RoundEnvironment round) {
        var elements = round.getElementsAnnotatedWith(Case.class); // (4)
        for (var element : elements) {
            if (!(element instanceof VariableElement)) {
                logger.error(element, "Element is not a variable"); // (5)
                continue;
            }
            
            var variable = (VariableElement) element;
            if (!types.isSameType(variable.asType(), types.type(String.class))) { // (6) (7) (8)
                logger.error(element, "Element is not a string"); // (9)
                continue;
            }
        }
        return false;
    }
}
```
Pretty much everything requires an annotation processing environment as illustrated above. 

At this junction, we have four solutions to overcome this pickle:
* Don’t bother unit testing
* Wait for something, anything to happen
* Mock/reimplement the annotation processing environment
* Smuggle the annotation processing environment outside of the compiler

To keep a long story short, we ended up becoming smugglers.

## Smuggler's Discovery
While trawling the web, I discovered Google's [compile-testing](https://github.com/google/compile-testing) project, a hidden gem buried beneath the swathes of resources. Through some clever hacks, the project managed to provide an annotation processing environment for unit tests albeit a little lackluster and limited. Exploring the project, it became obvious that it wasn't the panacea that we thought. The project suffered from a few limitations that we weren't able to stomach:

* Only supports JUnit 4. The annotation processing environment is only available through a JUnit rule, something that is no longer supported in JUnit 5. We have been using JUnit 5 for the longest time and don't intend to downgrade anytime soon.

* The utilities for working with the annotation processing environment is limited. It works, but it can be significantly more diverse and ergonomic.

* Inability to traverse the `Element`s and `TypeMirror`s of compiled files in a test. This is essential to allow compiled files to be used as test cases.

* Scope limitation of the annotation processing environment. The annotation processing environment is limited to the scope of a test method. This is inconvenient as initialization of test state cannot be shared and stored between multiple tests. Furthermore, the design lends itself to unexpected behaviour.
```java
class SomeTest {
  @Rule CompilationRule rule = new CompilationRule();
  Types types = rule.getTypes(); // Throws an exception even though it the method can be called

  @Test
  void test() {
    ...
  }
}
```

This isn't to say that the project is _bad_, just that our objectives are different. In fact, some parts of elementary is based on compile-testing. As its name implies, compile-testing focuses on testing the compilation of code, not annotation processing. That's not our objective. Our objective is to simplify unit testing annotation processors. Thus, after a healthy dose of _"Hold my beer"_ and _[Not Invented Here Syndrome](https://docs.oracle.com/javase/8/docs/api/java/util/logging/package-summary.html)_, the elementary project was conceived. 

## Elementary, My Dear Watson
With compile-testing as a foundation, we embarked on a quest to bring Elementary to life. Starting with a clean slate blessed us with the freedom to make decisions that would otherwise incite an angry mob with pitchforks and torches:

* Only support Java 11 & above. The module system in Java 9 introduced some breaking changes to the `jdk.compiler` module and `ClassLoader`s. We don't want to deal with that.

* Support only JUnit 5. We do not want to support a JUnit 4 equivalent that we do not use.

Our experience working on [Chimera code generation tool](https://github.com/Pante/chimera) told us that tests for annotation processors fell into the classic black-box and white-box testing categories. For small and/or simple annotation processors, it was more efficient to invoke the annotation processor inside a compiler against sample Java source files. As the complexity and size of an annotation processor increases, running the annotation processor against sample files yields diminishing returns. It will be far less tedious to isolate and test the individual logical components. Two different categories with two completely different sets of requirements.

## Box of Fun Things
Black-box testing annotation processors _can_ be fun. It _doesn't_ have to be a myriad of set-up, tear-down and configuration. Not accordingly to `JavacExtension` at least. For each test, `JavacExtension` compiles a suite of test cases with the given annotation processor(s). The results of the compilation is then funneled to the test method for subsequent assertions. All configuration is handled via annotations with no additional set-up or tear-down required. 

They say seeing is believing so let's get on with the seeing.

Our imaginary annotation processor is fairly straightforward. All it does is check whether an element that is annotated with `@Case` is also a string field. If an element isn't a string or variable, an error message is printed. Since it's _that_ straightforward, just black-box testing our annotation processor is enough.
```java
@SupportedAnnotationTypes({"*"})
class ImaginaryProcessor extends AnnotationProcessor {
    @Override
    public boolean process(Set<? extends TypeElement> set, RoundEnvironment round) {
        var elements = round.getElementsAnnotatedWith(Case.class);
        for (var element : elements) {
            if (element instanceof VariableElement)) {
                var variable = (VariableElement) element;
                if (!types.isSameType(variable.asType(), types.type(String.class))) {
                    logger.error(element, "Element is not a string");
                }
            } else {
                logger.error(element, "Element is not a variable");
            }
        }
        return false;
    }
}
```

Testing our imaginary annotation processor isn't too difficult either. All we need to do is to sprinkle a few annotations on the test class, create some test cases, check the compilation results, and Voila! We're done.
```java
import com.karuslabs.elementary.Results;
import com.karuslabs.elementary.junit.JavacExtension;
import com.karuslabs.elementary.junit.annotations.Case;
import com.karuslabs.elementary.junit.annotations.Classpath;
import com.karuslabs.elementary.junit.annotations.Options;
import com.karuslabs.elementary.junit.annotations.Processors;

@ExtendWith(JavacExtension.class)
@Options("-Werror")
@Processors({ImaginaryProcessor.class})
@Classpath("ValidCase.java")
class ImaginaryTest {
    @Test
    void process_string_field(Results results) {
        assertEquals(0, results.find().errors().count());
    }
    
    @Test
    @Classpath("InvalidCase.java")
    void process_int_field(Results results) {
        assertEquals(1, results.find().errors().contains("Element is not a string").count());
    }
}
```
Let's break down the code snippet.

* By annotating the test class with `@Options`, we can specify the [compiler flags](https://docs.oracle.com/en/java/javase/11/tools/javac.html) used when compiling the test cases. In this snippet, `-Werror` indicates that all warnings will be treated as errors.

* To specify which annotation processor(s) is to be invoked with the compiler, we can annotate the test class with `@Processors`. No prizes for correctly guessing which annotation processor in this snippet.

* Test cases can be included for compilation by annotating the test class with either `@Classpath` or `@Inline`. Java source files on the classpath can be included using `@Classpath` while strings inside `@Inline` can be transformed into an inline source file for compilation. In this snippet, both [`ValidCase.java`](https://github.com/Pante/elementary/blob/master/elementary/src/test/resources/ValidCase.java) and [`InvalidCase.java`](https://github.com/Pante/elementary/blob/master/elementary/src/test/resources/InvalidCase.java) is included for compilation.

* An annotation's scope is tied to its target's scope. If a test class is annotated, the annotation will be applied for all test methods in that class. On the same note, an annotation on a test method will only be applied on said method.

* `Results` represent the results of a compilation. We can specify `Results` as a parameter of test methods to obtain the compilation results. In this snippet, `process_string_field(...)` will receive the results for `ValidCase.java` while `process_int_field(...)` will receive the results for both `ValidCase.java` and `InvalidCase.java`.

## Pandora's Box
This is where things become really interesting. White-box testing isn't as simple as invoking an annotation processor since the possibilities of what a test is trying to prove is unlimited. In a black-box test, we need only to prove that the compilation results of a known annotation processor agaisnt a fixed number of files matches certain criterias. On the contrary, in a white-box test, we do not know why, what and how a component is being tested. The best we can do is make the annotation processing environment accessible inside the test class.

_"It can't be that difficult to smuggle an annotation processing environment, compile-testing already does that."_ Well, somewhat. 



## <— old content —>

Ironically, it is the good design of the [`java.compiler`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/module-summary.html) module which rely on an abundance of abstract types that is it's achille's heel. With abstract types, it is difficult to reason about intended behaviour. Since most types are abstract and it is difficult to reason about intended behaviour, it is even more difficult to create proper stubs for said abstract types.

We can't just _"peek definition"_ inside our IDEs to view the implementation either since there _is no_ implementation. We can view the source code of the compiler, but that alone is tedious enough to put off most people. We can read the language specification to better understand the language model, but I find most people will cry witchcraft and sorcery.

What if I now told you that it didn't have to be so hard? That it _could_ all have been avoided? Emphasis on _could_, if only [JEP 119: javax.lang.model Implementation Backed by Core Reflection](https://openjdk.java.net/jeps/119) had shipped with Java 8 instead of crashing and burning. Great, now I'm annoyed.

<-- Older Content -->

#### The problem with annotation processors

Annotation processing is hard to test. Period. This is due to the entire annotation processing environment, i.e. `javax.lang.model.*` being unavailable except during Java compilation. In fact, most of the `javax.lang.model.*` related packages consists exclusively of interfaces with no concrete implementation. On a similar note, should [JEP 119: javax.lang.model Implementation Backed by Core Reflection](https://openjdk.java.net/jeps/119) have been released with JDK 8, this will have had been a non-problem. There does not seem to be much progress but fingers crossed nevertheless.

Unfortunately, I could not afford to just cross my fingers and wait for the issues to magically resolve themselves. The issues with testing still persisted. From what we gathered, the solutions fell into two categories, either mock/re-implement the entire annotation processing environment or somehow obtain an annotation processing environment outside the bounds of Java compilation. Both had its own hurdles to overcome, but I ultimately elected to smuggle an annotation processing environment outside the Java compiler.

A problem bigger than testing annotation processors is mocking/re-implementing the environment. Until I started using elementary, all the types and elements were manually mocked which was tedious and the exact reason why I started loathing testing in the first place, so that was thrown out of the window pretty quickly. In regards to re-implementing the environment, it boiled down to trust, or a lack thereof. Only a few seemingly unmaintained proof-of-concept re-implementations existed. How can I trust those implementations to behave exactly the same as the actual environment? If anything, having a wrongly re-implemented environment is even worse than none. Furthermore, the specifications behind the behaviour of `javax.lang.model.*` related packages is anything but trivial (it's pretty much the specifications for the Java language). Furthermore, re-implementing the environment is prone to breakage when new language features, i.e records are released. This ruled out mocking/re-implementing the environment.

