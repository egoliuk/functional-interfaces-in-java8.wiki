If you already understand functional-style programming and just want to read "how-to" with examples of code, please cast anchor [here](#howto).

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