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

Be careful, some functional interfaces define methods with the default implementation (another innovation in Java 8), but some of the specialized versions of these interfaces don't support those methods. Probably, this suddenly and strange for you, so you can click on [this](#specialization) link to familiarize with these differences and omissions.

In any unclear situation run through the <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html">API</a>.

<a name="why"></a>
### A few words, about a functional interface as a concept

Actually, functional interfaces are not something new, and previously known as Single Abstract Method interfaces (SAM Interfaces). 

Let's create one of it.
```java
@FunctionalInterface
public interface SimpleFI {
    /**
     * Single abstract method
     */
    void apply();
}
```

It is a simple functional interface, that represents an operation that accepts no input argument and returns no result. This interface is expected to operate via side-effects.

What exactly we could to do with it in Java 7? Let's initialize an instance of an anonymous class that implements the SimpleFI, to print "Hello world!".

```java
        SimpleFI instanceOfFI = new SimpleFI() {
            @Override
            public void apply() {
                System.out.println("Hello world!");
            }
        };
```

And run `apply` method explicitly:

```java
        instanceOfFI.apply();
```

Something like this we could do in Java 7. So why the concept of the Functional interface has been introduced in Java 8?

Now, instead of explicitly creating an instance of functional interface with an implementation a single abstract method and an explicit call to this method in the code, we can use a lambda expression. In Java 8, we’d do it as shown in the following code.

```java
        SimpleFI instanceOfFI = () -> System.out.println("Hello world!");
        instanceOfFI.apply();
```

Lambda expression `() -> System.out.println("Hello world!")` is a block of code with parameters. 
Until now, you could not just pass blocks of code anywhere. Java is an object-oriented programming language, so that, you had to create an object that has a method with the correct code and then pass the object. But, Lambda expressions enable you to treat functionality as method argument, or code as data. How is it possible? 

The designers of Java decided to strictly adhere to a familiar interface concept, instead of adding new types of features to the language. For example, in Java, you can not assign a lambda expression to a variable of type Object, because Object is not a functional interface. You can put a lambda expression whenever the expected object implements an interface with a single abstract method. 

Of Course, a functional method can accept input arguments and can return a result. 
Or even you can implement generic algorithms that work on objects of different types, by using generics.

Look at a generic version of it that accepts, as a parameter, any data type, and returns, as a result, any data type. 
```java
@FunctionalInterface
public interface GenericFI<T, R>  {
    /**
     * Applies this function to the given argument.
     *
     * @param t the function argument
     * @return the function result
     */
    R apply(T t);
}
```

For example, this function can be applied to return Integer from String:
```java
        GenericFI<String, Integer> toInteger = (String str) -> Integer.valueOf(str);
        System.out.println(toInteger.apply("123").getClass().getTypeName());
````

Look at this expression `(String str) -> Integer.valueOf(str)` more detail.
A lambda expression consists of the following:
- A comma-separated list of formal parameters enclosed in parentheses. The `GenericFI.apply` method contains one parameter, *str*, which represents an instance of the String class. You can omit the data type of the parameters in a lambda expression. In addition, you can omit the parentheses if there is only one parameter. For example, the following lambda expression is also valid: `str -> Integer.valueOf(str)`
- The arrow token, `->`
- A body, which consists of a single expression or a statement block. This example uses the following expression: `Integer.valueOf(str)`

Imagine that expression is transformed from this 
``` java
str -> Integer.valueOf(str)
```
to this
```java
           public void apply(String str) {
               System.out.println("Hello world!");
           }
```

How do you determine the type of a lambda expression? 

I created a helper method to apply a GenericFI and display results for String argument.

```java
    public static void eval(String str, GenericFI<String, Integer> toInteger) {
        System.out.println(toInteger.apply(str));
    }
```

When the Java runtime invokes the method eval(), it's expecting a data type of GenericFI<String, Integer>, so the lambda expression is of this type. The data type that these methods expect is called the target type. To determine the type of a lambda expression, the Java compiler uses the target type of the context or situation in which the lambda expression was found. It follows that you can only use lambda expressions in situations in which the Java compiler can determine a target type. For method arguments, the Java compiler determines the target type with two other language features: overload resolution and type argument inference.

In a nutshell, behind the scenes, the single abstract method of functional interfase executes the body of the lambda expression.

For example:
```java
    eval("123", str -> Integer.valueOf(str));
```

I hope this introduction helped you to understand a relationship between lambda expressions and functional interfaces.

There are a few common use cases that can be represented and implemented by functional interfaces and lambdas. The designers of Java 8 have created a new package called <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html">java.util.function</a> to define these common functions. Instead of writing our own functional interfaces for common use cases, we can use the standard library. 
For example, the above-mentioned interface GenericFI<T, R> already had been defined in Java 8 as <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html">Function<T, R></a>.

We’ll discuss each one of these interfaces in the next sections.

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

<a name="howto"></a>
### How-to use functional interfaces. Code examples.

#### Predicate

**definition:** Predicate <T> interface is a functional interface with a single abstract test method, that accepts one argument and returns a **boolean** value. In a nutshell, Predicate is a function for checking a condition. This interface signifies that an argument is tested to be true or false.

The following example shows how to use it. Create a collection of integers to demonstrate.
```java
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);
```

Create a predicate to checks whether the integer is an even number. Then evaluate this predicate on the given argument and display results.
```java
        Predicate<Integer> predicateForEvenNumbers = n -> n % 2 == 0;
        eval(integers, predicateForEvenNumbers, "Print even numbers:");
// Print even numbers:
// 2
// 4
// 6
// 8
```

**default methods**

Interface **Predicate<T>** contains methods with the default implementation, allowing you to build complex conditions (`and`, `or`, `negate`). The following example shows how to use them.
```java
        Predicate<Integer> predicateForEvenNumbers = n -> n % 2 == 0;
        Predicate<Integer> predicateGreaterThanFive = n -> n > 5;
        eval(integers, predicateForEvenNumbers.and(predicateGreaterThanFive), "Print even numbers greater than 5:");
// Print even numbers greater than 5:
// 6
// 8
```

the same:
```java
        eval(integers, n -> n % 2 == 0 && n > 5, "Print the same:");
```

Display the result that represents the logical negation of the predicate (displays odd numbers):
```java
        eval(integers, predicateForEvenNumbers.negate(), "Print odd numbers:");
// Print odd numbers:
// 1
// 3
// 5
// 7
// 9
```

Display all the numbers that satisfy a first condition (all even numbers) or any odd number greater than 5:
```java
        eval(integers, 
                predicateForEvenNumbers.or(predicateForEvenNumbers.negate().and(predicateGreaterThanFive)), 
                "Print all even numbers or odd numbers greater than 5:");
// Print all even numbers or odd numbers greater than 5:
// 2
// 4
// 6
// 7
// 8
// 9
```

Display result of test for null-safe method `isEqual`
```java
        System.out.println("Print test for method isEqual:");
        Predicate<String> fromString = Predicate.isEqual("this value");
        Predicate<String> fromNull = Predicate.isEqual(null);
        System.out.println(fromString.test("this value"));
        System.out.println(fromString.test("another value"));
        System.out.println(fromString.test(null));
        System.out.println(fromNull.test(null));
// Print test for null-safe method isEqual:
// true
// false
// false
// true
```

#### Consumer

**definition:** Consumer<T> interface is a functional interface whose functional method is `accept`. Consumer represents an operation that accepts a single input argument and returns no result. Unlike most other functional interfaces, Consumer is expected to operate via side-effects. This is mostly used to perform operations on the arguments such as persisting the entities, sending messages (for example emailing), printing a string etc. 

```java
        System.out.println("Print \"Hello world!\":");
        Consumer<String> simpleCunsumer = str -> System.out.println(str);
        simpleCunsumer.accept("Hello world!");
// Print "Hello world!":
// Hello world!
```

**default methods**

Interface **Consumer<T>** contains method with the default implementation. 
`andThen` method returns a composed Consumer that performs, in sequence, **this** operation followed by the **after** operation. 

```java
        System.out.println("Use andThen method:");
        Consumer<String> firstConsumer = str -> System.out.print(str.toUpperCase() + " ");
        Consumer<String> secondConsumer = str -> System.out.print(str.toLowerCase());
        firstConsumer.andThen(secondConsumer).accept("Hello, world!");
// Use andThen method:
// HELLO, WORLD! hello, world!
```

#### Supplier

**definition:** Supplier represents a supplier of the specified type's result. Unlike functions, suppliers do not accept arguments. This is a functional interface whose functional method is `get`.

```java
        Supplier<String> supplier  = () -> "Hello world!";
        System.out.println(supplier.get());
// Hello world!
```

**note**: There is no requirement that a new or distinct result be returned each time the supplier is invoked.

#### Function

**definition:** A Function is a function interface whose single abstract functional method is `apply`, that accepts one argument of type T and produces a result of type R, by applying specified logic.
The default methods (`compose`, `andThen`) can be used to construct backtraces.

For example, this Function can be applied to return Integer from String:
```java
        Function<String, Integer> toInteger = str -> Integer.valueOf(str);
        System.out.println("Result type is " + toInteger.apply("123").getClass().getTypeName());
// Result type is java.lang.Integer
```

**default methods**

Function andThen returns a composed function that first applies this function to its input, and then applies the after function to the result.
For example, this Function can be applied to parse Integer to String and then calls `andThen` method of previously Function, that returns Integer from String:
```java
        Function<Integer,String> converter = (integer)-> Integer.toString(integer);
        Function<String, Integer> reverse = (string)-> Integer.parseInt(string);
        System.out.println(converter.apply(42).length());
        System.out.println(converter.andThen(reverse).apply(42));
// 2
// 42
```

Example with `compose` method:
```java
        System.out.println(converter.apply(777).length());
        System.out.println(converter.compose(reverse).apply("777"));
// 3
// 777
```

Function `identity` returns a function that always returns its input argument:
```java
        Function<Integer,Integer> id = Function.identity();
        System.out.println(id.apply(3));
        System.out.println(id.apply(3).getClass().getTypeName());
// 3
// java.lang.Integer
```

UnaryOperator is a specialization of Function for the case where the operand and result are of the same type.
```java
        UnaryOperator<Integer> unaryOperator = integer -> integer*integer;
        System.out.println(unaryOperator.apply(2));
// 4
```

BinaryOperator represents an operation upon two operands of the same type, producing a result of the same type. Besides BinaryOperator interfaces defines minBy and maxBy methods, which returns the lesser or the greater (respectively) of two elements according to the specified Comparator.
```java
        BinaryOperator<Integer> adder = (n1, n2) -> n1 + n2;
        System.out.println(adder.apply(3, 4));
        BinaryOperator<Integer> getMin = BinaryOperator.minBy((n1, n2) -> n1 > n2 ? 1 : n1 == n2 ? 0 : -1);
        System.out.println(getMin.apply(2, 3));
        BinaryOperator<Integer> getMax = BinaryOperator.maxBy((n1, n2) -> n1 > n2 ? 1 : n1 == n2 ? 0 : -1);
        System.out.println(getMax.apply(2, 3));
// Sum -> 7
// Min value -> 2
// Max value -> 3
```

As I said before, some of the specialized versions of these interfaces don't support default methods that had been defined in the generic functional interface.  So you can read next section to familiarize with these differences and omissions.

<a name="specialization"></a>
### Additional functionality. Omissions of default methods in the different specializations.

- [Consumer](#specialization.consumer)
- [Predicate](#specialization.predicate)
- [Supplier](#specialization.supplier)
- [Function and Operator](#specialization.function)

<a name="specialization.consumer"></a>
#### Consumer

##### Additional default methods

- `andThen` - returns a composed Consumer that performs, in sequence, this operation followed by the after operation.

##### Omissions of default methods in the different specializations.

All one-arity specializations of Consumer (DoubleConsumer, IntConsumer, LongConsumer etc.) define `andThen` methods to construct backtraces.

*Consumer and its primitive variations*

| \ | andThen |
| ------ | -----: |
|  Consumer<T>  |  yes  |
|  DoubleConsumer  |  yes  |
|  IntConsumer  |  yes  |
|  LongConsumer  |  yes  |

In addition, the package *java.util.function* defines a BiConsumer functional interface, that represents an operation that accepts two input arguments and returns no result. This is the two-arity specialization of Consumer and it also defines `andThen` method. But the primitive variations for BiConsumer (ObjDoubleConsumer, ObjIntConsumer and ObjLongConsumer) don't define any methods to construct backtraces. 

*BiConsumer and its primitive variations*

| \ | andThen |
| ------ | -----: |
|  BiConsumer<T,U>  |  yes  |
|  ObjDoubleConsumer<T>  |  no  |
|  ObjIntConsumer<T>  |  no  |
|  ObjLongConsumer<T>  |  no  |

<a name="specialization.predicate"></a>
#### Predicate

##### Additional default methods

- `and` - returns a composed predicate that represents a short-circuiting logical *AND* of this predicate and another. 
- `negate` - returns a predicate that represents the logical negation of this predicate.
- `or` - returns a composed predicate that represents a short-circuiting logical *OR* of this predicate and another.
- `identity` - returns a predicate that tests if two arguments are equal according to null-safe `equals` method of <a target="_blank" href="https://docs.oracle.com/javase/7/docs/api/java/util/Objects.html">Objects</a>.

##### Omissions of default methods in the different specializations.

Definition of Predicate<T> interface is a generic type accepting any type T. In addition, the package *java.util.function* defines a DoublePredicate, IntPredicate and LongPredicate functional interfaces, that are the primitive type specializations of Predicate.

Also, the Java 8 provides a BiPredicate<T, U> functional interface, that represents a boolean-valued function of two arguments. This is the two-arity specialization of Predicate.

All variations of the predicate (Predicate <T>, BiPredicate<T, U>, DoublePredicate, IntPredicate and LongPredicate) define the same composition and modification methods: `and`,` negate`, `or`.

| \ | and | negate | or | isEqual |
| ------ | ------ | ------ | ------ | -----: |
|  Predicate<T>  |  yes  |  yes  |  yes  |  yes  |
|  DoublePredicate  |  yes  |  yes  |  yes  |  no  |
|  IntPredicate  |  yes  |  yes  |  yes  |  no  |
|  LongPredicate  |  yes  |  yes  |  yes  |  no  |
|  BiPredicate<T, U>  |  yes  |  yes  |  yes  |  no  |

<a name="specialization.supplier"></a>
#### Supplier

All the primitive variations for Supplier (DoubleSupplier, IntSupplier, LongSupplier, BooleanSupplier) have no default methods.

Unlike to other functional interfaces, there is no two-arity specialization of Supplier.

<a name="specialization.function"></a>
#### Function and Operator

##### Additional default methods

- `compose` - returns a composed function that first applies the before function to its input, and then applies this function to the result.
- `andThen` - returns a composed function that first applies this function to its input, and then applies the after function to the result.
- `identity` - returns a function that always returns its input argument.
- `minBy` - returns a BinaryOperator which returns the lesser of two elements according to the specified Comparator.
- `maxBy` - returns a BinaryOperator which returns the greater of two elements according to the specified Comparator.

##### Omissions of default methods in the different specializations.

The package *java.util.function* defines the widest variety of Functional interfaces, which are specializations of Function for the different cases.

The primitive variations of Function<T>(DoubleFunction,  ToDoubleFunction, DoubleToIntFunction, DoubleToLongFunction, IntFunction, ToIntFunction, IntToLongFunction, IntToDoubleFunction, LongFunction, ToLongFunction, LongToDoubleFunction, LongToIntFunction) define no composition or modification methods (`compose`, `andThen`).

| \ | compose | andThen | identity |
| ------ | ------ | ------ | -----: |
|  Function<T,R>  |  yes  |  yes  |  yes  |
|  DoubleFunction<R>  |  no  |  no  |  no  |
|  IntFunction<R>  |  no  |  no  |  no  |
|  LongFunction<R>  |  no  |  no  |  no  |
|  ToDoubleFunction<T>  |  no  |  no  |  no  |
|  ToIntFunction<T> |  no  |  no  |  no  |
|  ToLongFunction<T>  |  no  |  no  |  no  |
|  DoubleToIntFunction  |  no  |  no  |  no  |
|  DoubleToLongFunction  |  no  |  no  |  no  |
|  IntToDoubleFunction |  no  |  no  |  no  |
|  IntToLongFunction  |  no  |  no  |  no  |
|  LongToDoubleFunction  |  no  |  no  |  no  |
|  LongToIntFunction  |  no  |  no  |  no  |

But, the package *java.util.function* also defines a UnaryOperator<T> interface, that is not just convention about specialization of Function for the case where the operand and result are of the same type. Actually, UnaryOperator is an inheritor of Function. So, it inherits all the composition or modification methods.

The primitive variations for UnaryOperator<T> (IntUnaryOperator, LongUnaryOperator, DoubleUnaryOperator) define the same composition or modification methods (`compose`, `andThen`) and a `identity` method.

| \ | compose | andThen | identity |
| ------ | ------ | ------ | -----: |
|  UnaryOperator<T>  |  inherit  |  inherit  |  yes  |
|  DoubleUnaryOperator  |  yes  |  yes  |  yes  |
|  IntUnaryOperator  |  yes  |  yes  |  yes  |
|  LongUnaryOperator  |  yes  |  yes  |  yes  |

And that is not all. There are BiFunction<T, U, R> and BinaryOperator<T> functional interfaces in the package *java.util.function*.
This is the two-arity specializations of Function or UnaryOperator respectively and it also defines `andThen` method.

| \ | compose | andThen | identity |
| ------ | ------ | ------ | -----: |
|  BiFunction<T,U,R>  |  no  |  yes  |  no  |
|  ToDoubleBiFunction<T,U>  |  no  |  no  |  no  |
|  ToIntBiFunction<T,U>  |  no  |  no  |  no  |
|  ToLongBiFunction<T,U>  |  no  |  no  |  no  |

Besides BinaryOperator interfaces defines `minBy` and `maxBy` methods, which returns the lesser or the greater (respectively) of two elements according to the specified Comparator.

But the primitive variations for BiFunction (ToLongBiFunction, ToIntBiFunction, ToDoubleBiFunction) and BinaryOperator (DoubleBinaryOperator, IntBinaryOperator, LongBinaryOperator) define no composition, modification or comparison methods.

| \ | compose | andThen | identity | minBy | maxBy |
| ------ | ------ | ------ | ------ | ------ | -----: |
|  BinaryOperator<T>  |  no  |  inherit  |  no  |  yes  |  yes  |
|  DoubleBinaryOperator  |  no  |  no  |  no  |  no  |  no  |
|  IntBinaryOperator  |  no  |  no  |  no  |  no  |  no  |
|  LongBinaryOperator  |  no  |  no  |  no  |  no  |  no  |

<a name="finale"></a>
### Finale

This article has described the functional interfaces, which appeared in Java 8. They allow us to use lambda expressions and method references. This provides the support of programming in a functional style. In the next article, we will look at functional-style operations on streams of elements, such as map-reduce transformations on collections.

I hope you found what you were looking for. The code examples, that show how functional interfaces can be used in the the Java 8, are available on
<a target="_blank" href="https://github.com/Flibberty-GEA/functional-interfaces-in-java8">GitHub</a>.