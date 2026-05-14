# Factories and constructors

To simplify construction (which assists some backends more than others), we want constructors to be simple and then use factory methods to do fancier logic.

## Earlier discussion by Mike

To get rid of constructors as a member type, I'd like to hash out how constructor-less Temper would translate.

I'm thinking we need static factory methods.
The benefits of *factory method*s over constructors:
- each has a name, so no overloading necessary
- it's not possible to use *this* as an rvalue before populating all fields, so it's trivial to define semantics of method calls invoked during construction
- the *new* operator doesn't need to do extra work to only allow access to *private* constructors.

### What is a factory?

A factory is a static function that *may* invoke the *createThis* operator with a value for each backed field in declaration order.

### Default constructor/factory

The code that assembles a default constructor from parenthesized fields and initializer expressions would instead become a factory with the name `new`.

### Translating to constructors when idiomatic?

But when should a factory method translate to a constructor in a backend?
In JS and Python, it's idiomatic to invoke the constructor to construct a value of a class, not to invoke a static function.

If we have a concept of a *primary* constructor, is that sufficient?
Or might we need multiple constructors that *should* map to a class constructor where those are idiomatic?
