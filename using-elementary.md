## Getting Started with Elementary

This article describes how to unit test an annotation processor using Elementary. It is assumed that the reader is already familiar with annotation processing and the [`javax.lang.model.*`](https://docs.oracle.com/en/java/javase/11/docs/api/java.compiler/javax/lang/model/package-summary.html) packages. 

#### Requirements
Elementary requires Java 11+ and a minimum JUnit version of `5.7.1`.

#### Getting help
Ask Elementary related questions in [Karus Labs' discord](https://discord.gg/eBDVT2guwV).

## Writing a Unit Test for an Annotation Processor

To assist with unit testing annotation processors, Elementary provides two JUnit extensions, the `JavacExtension` and `ToolsExtension`. In the subsequent sections, we shall further elaborate how to use both extensions. Most configuration is managed through annotations on the test class/method. A typical usage of the `ToolsExtension` is similar to the following:

```java
import com.karuslabs.elementary.junit.Cases;
import com.karuslabs.elementary.junit.Tools;
import com.karuslabs.elementary.junit.ToolsExtension;
import com.karuslabs.elementary.junit.annotations.Case;
import com.karuslabs.elementary.junit.annotations.Introspect;
import com.karuslabs.utilitary.type.TypeMirrors;

import javax.lang.model.element.Element;
import javax.lang.model.element.VariableElement;
import javax.lang.model.type.TypeMirror;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(ToolsExtension.class)
@Introspect
class ToolsExtensionExampleTest {
    
    Lint lint = new Lint(Tools.typeMirrors());
    
    @Test
    void lint_string_variable(Cases cases) { // Cases can also be obtained via Tools.cases() and used to initialize a field
        var first = cases.one("first");
        assertTrue(lint.lint(first));
    }
    
    @Test
    void lint_method_that_returns_string(Cases cases) {
        var second = cases.get(1);
        assertFalse(lint.lint(second));
    }
    
    static class Sample {
        @Case("first") String first;
        @Case String second() { return ""; }
    }
    
}

class Lint {
    
    final TypeMirrors types;
    final TypeMirror expectedType;
    
    Lint(TypeMirrors types) {
        this.types = types;
        this.expectedType = types.type(String.class);
    }
    
    /**
     * Determines if the given element is a string variable.
     * 
     * @param element the element
     * @return {@code true} if the given element is a string variable
     */
    public boolean lint(Element element) {
        if (!(element instanceof VariableElement)) {
            return false;
        }
        
        var variable = (VariableElement) element;
        return types.isSameType(expectedType, variable.asType());
    }
    
}
``` 

#### Annotations
Elementary supports the following annotations for configuring extensions.

| Annotation | Description | Used By |
| ---------- | ----------- | ------- |
| `@Case`    | Used to annotate a test case which `Element` representation can be retrieved in a test. | `ToolsExtension` |
| `@Classpath` | Denotes a class on the classpath to be included for compilation. | `JavacExtension` `ToolsExtension` |
| `@Inline` | Denotes a string representation of a class to be included for compilation. | `JavacExtension` `ToolsExtension` |
| `@Introspect` | Denotes that the annotated class is to be included for compilation. Requires additional setup. | `ToolsExtension` |
| `@Options` | Denotes the compiler options to be used during compilation | `JavacExtension` |
| `@Processors` | Denotes the annotation processors to be applied during compilation. | `JavacExtension` |
| `@Resource` | Denotes a resource on the classpath to be included for compilation. | `JavacExtension` `ToolsExtension` |


## The `JavacExtension`

## The `ToolsExtension`

## The Case for Cases






