The main goal of this article is to present classified information about Functional interfaces in Java 8. 
All information had been structured and presented using a static structure diagrams, code examples, tables with differences or omissions, and other useful structured stuff. Under the cut.

<!--more-->

### Overview

* [A few words](#why), about a functional interface as a concept.
* [Description of relationships](#hierarchy) among new functional interfaces in Java 8. Static Structure diagrams. 
* [How-to](#howto) use functional interfaces. Code examples.
* [Additional functionality.](#specialization) Omissions of default methods in the different specializations.
* [Finale](#finale)

If you yet don't know how to use lambda expressions or you don't know for what Functional interfaces have been defined in Java 8, you can find a brief [introduction](#).

If you already understand functional-style programming and just want to read "how-to" with examples of code, please cast anchor [here](#howto).

Java 8 provides specialized versions of functional interfaces for specific use cases. For more detail about the hierarchy of those interfaces, skip ahead to [this](#hierarchy) section. 

Be careful, some functional interfaces define methods with the default implementation (another innovation in Java 8), but some of specialized versions of these interfaces don't support those methods. Probably, this suddenly and strange for you, so you can click on [this](#specialization) link to familiarize with these differences and omissions.

In any unclear situation ~~go to bed~~ run through the <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html">API</a>.

<a name="finale"></a>
### Finale

This article has described the functional interfaces, which appeared in Java 8. They allow us to use lambda expressions and method references. This provides the support of programming in a functional style. In the next article, we will look at functional-style operations on streams of elements, such as map-reduce transformations on collections.

I hope you found what you were looking for. The code examples, that show how functional interfaces can be used in the the Java 8, are available on
<a target="_blank" href="https://github.com/egoliuk/functional-interfaces-in-java8">GitHub</a>.