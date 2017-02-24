Java 8 provides specialized versions of functional interfaces for specific use cases. For more detail about the hierarchy of those interfaces, skip ahead to [this](#hierarchy) section. 

<a name="hierarchy"></a>
### Description of relationships among new functional interfaces in Java 8. Static Structure diagrams. 

The new package java.util.function defines a wide variety of *Functional interfaces*, that provide target types for lambda expressions and method references. They can be divided into several categories or groups, according to their expected behavior.

Look at the diagram, to see the relationships between the different specializations of functional interfaces.

![](https://github.com/egoliuk/functional-interfaces-in-java8/blob/master/resources/diagram/FI_unary_diagram.jpg)

The first group includes unary functional interfaces, that have a functional method which accepts one argument or doesn't accept anyone.
- **Function**: Represents a function that accepts one argument and produces a result.
- **Predicate**: Represents a predicate (boolean-valued function) of one argument.
- **Supplier**: Represents a supplier of results, doesn't take parameters.
- **Consumer**: Represents an operation that accepts a single input argument and returns no result (void).

Besides these functions, Java 8 provides specialized versions of these functions for specific use cases. For example, if we know that both the input and output types are the same, we could use UnaryOperator which extends a Function.

Adding to the above, there are other interfaces that represent the primitive specializations: DoubleUnaryOperator, LongUnaryOperator, IntUnaryOperator etc. They deal with operations on primitives such as a double to produce a double or long to return a long, etc. Just like other functional interfaces that have children for special cases, such as IntPredicate or LongConsumer or BooleanSupplier, etc. For example, IntToLongFunction expects an int-valued argument and produces a long-valued result. 

There are use cases that may have to operate on two arguments. For example, a function that expects two arguments and produces a result by operating on these two arguments. This two-arity type of common functionality has been covered by interfaces, such as BiPredicate, BiConsumer, BiFunction, etc. 
- **BiFunction**: Represents a function that accepts two arguments and produces a result.
- **BiPredicate**: Represents a predicate (boolean-valued function) of two arguments.
- **BiConsumer**: Represents an operation that accepts two input arguments and returns no result (void).

![](https://github.com/egoliuk/functional-interfaces-in-java8/blob/master/resources/diagram/FI_binary_diagram.jpg)

There are a lot of such specializations, so in the next sections, we'll look at them more in detail.