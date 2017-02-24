Be careful, some functional interfaces define methods with the default implementation (another innovation in Java 8), but some of the specialized versions of these interfaces don't support those methods. Probably, this suddenly and strange for you, so you can click on [this](#specialization) link to familiarize with these differences and omissions.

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