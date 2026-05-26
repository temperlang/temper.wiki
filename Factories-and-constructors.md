# Factories and constructors

To simplify construction, we want constructors to be simple and then use factory methods to do fancier logic. This assists some backends more than others. For example in Rust, to allow using `this` before all properties are set, I think we'd need to layer some properties in `Option`, which would be unpleasant. And using `this` before everything is set still has awkward semantics in other languages, too.

Here's an example dynamic interpreter problem that maybe should be statically checked, for example:

```ts
$ class Hi(private a: Int) { public b: Int = inc(a); public inc(i: Int): Int { b + i } }
interactive#2: Hi__0
$ new Hi(1).b
interactive#3: fail
```

TODO How does this topic relate to avoiding reference cycles?

TODO We might should write up translations from examples here into target languages.

## Tom's current recommendation

- Allow only one public or private constructor (syntax?)
- Private constructor implied by no head constructor?
- Prohibit using `this` except for reading/writing backing properties until all properties are set
- Prohibit writing any property more than once until all have been set
- Some of Mike's discussion and example code below relates to the `this` prohibition
- Don't worry about special factories (although static methods accessing private constructor would already be allowed, and special manual helper types with their own constructors could be made as wanted if people don't like just using positional args on static methods)

I just don't feel a need for new special fanciness, and I'm unsure at the moment about how to translate the special constructor things well to other languages. But maybe I'm just being slow on that.

## Earlier discussion by Mike (December 2024)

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

### More specifics

My inclination is to allow a static method to have a notation like `@factory` decorator that takes some parameter that determines whether backends should consider it as preferring to represent it as a constructor.

A support network flag might indicate whether the backend wants *TmpL* with:

-  *TmpL.Constructor*s and maybe some static factory methods that invoke a private copy-constructor OR
- only factory methods that may invoke a *populateRecord* special.

A populate record special might include the type and zero or more fields in declaration order to make it easy to convert to a Lua table style.

### Syntax sugar

I think in the frontend, we'd need to have object syntax (`{ field: expr, ... }`) syntax look for and invoke these instead of constructors which should be an easy fix.

That should simplify typing as which constructor is invoked becomes recorded in the AST early.

`new TypeName(...)` syntax could become syntactic sugar for `TypeName.new(...)` if we choose the convention that the auto-generated factory (see above) is like `@factory(true) public static new(...)`.

### Example

Anyway, I'm thinking a non-default factory function might look like this:

```ts
class C(public x: Int, public b: Boolean) {
  @factory(true /* translate to class constructor where applicable */)
  public static fromString(s: String): C {
    let x: Int;
    let b: Boolean,
    // Parse s and figure
    ...
    
    // Actually allocate memory and copy fields
    // Using `this` this way is illegal unless the `@factory` decoration is present.
    let c = this(x, b);
    
    // Now that the value has been constructed, you can call methods
    // to do things.
    c.reset();

    // Finally, return the constructed value.
    return c;
  } 
```

To convert a factory to a Java- or JS-style constructor, where `this` is known at the start, it has to be the case that all control flows through exactly one `this(...)` and that that is returned.
*UseBeforeInit* would be a place to check that.  Informal ways of representing errors might mesh badly with that because Java/C#/Python style constructors typically don't control their return value.

### Further example

In this view, the only constructor is the default constructor, and it is just a copy constructor.  I'm leaning towards not actually representing it in the frontend.

For example,

```ts
// Input temper
class C(
  public x: Int,
  @noProperty y: Int,
) {
  public z: Int = y + 1;
  public w: Int;
  constructor {
    w = x - z;
  }
  do {
    reset();
  }
}

// After
class C {
  public let x: Int;
  public let z: Int;
  public let w: Int;

  // Auto-generated factory
  @factory public static new(x: Int, y: Int): C {
    // ^^^ Factory parameters from parentheses above

    // Here are locals to collect values for non-parameter backed properties
    let z: Int;
    let w: Int;
    // initializers and constructor blocks that may not use this
    z = y + 1;
    w = x - 1;
    // Invocation of private copy constructor
    let created = new(x, z, w);
    // Do blocks that may nudge the created value into an invariant preserving state
    created.reset();
    // Return the created value
    return created;
  }
}
```

### Q (from Tom) & A (from Mike)

> Is the assignment to `w` ... just to demo options?

Yes, the `w` assignment is just for demo purposes.

> I suspect `new(x, z, w)` is best not using the same name as the generated `new` factory?

Yeah.  The special create-a-value syntax needs to be unambiguous.
I'd rather avoid anything that depends on the class name though.
Maybe I just need a `builtins.getInitializedObjectValue` that, like `getp`/`setp` can only appear as a direct call and only in certain contexts, and like those, it doesn't matter if the name is ugly.

And calling the implied factory `new` is probably a bad idea.  Maybe just picking a name like `create` for the implied factory.

It seems like most other factories should use any implied factory.
