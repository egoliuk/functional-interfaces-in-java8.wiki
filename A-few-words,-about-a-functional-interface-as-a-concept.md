If you yet don't know how to use lambda expressions or you don't know for what Functional interfaces have been defined in Java 8, you can find a brief introduction under the cut. 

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