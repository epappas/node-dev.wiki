# JavaScript - es5 - Style code

This documentation abstracts the preferred coding style for any front-end
(client-side), implementation. The dos and don'ts that are listed here are
should be compatible with IE8+, FF 35+, Chrome 40+, Safari 6.1+.

## TL;DR;

Download the following files and place them in your JS project

- [.jscsrc](https://gist.githubusercontent.com/epappas/07b3c5f573de64995360/raw/44bd63c54e643730ecd09292bfa1077083a80ba5/.jshintrc)
- [.jshintrc](https://gist.githubusercontent.com/epappas/07b3c5f573de64995360/raw/93b0af72371ed565a1a5f8db235a1f0b3a84c477/.jscsrc)

## Language Rules & Syntax preferences

- [var](https://github.com/epappas/node-dev/wiki/js-es5#var)
    - [var:: Spacing](https://github.com/epappas/node-dev/wiki/js-es5#var-spacing)
    - [var:: Ordering](https://github.com/epappas/node-dev/wiki/js-es5#var-ordering)
- [Constants](https://github.com/epappas/node-dev/wiki/js-es5#constants)
- [Primitives](https://github.com/epappas/node-dev/wiki/js-es5#primitives)
- [Arrays](https://github.com/epappas/node-dev/wiki/js-es5#arrays)
- [Objects](https://github.com/epappas/node-dev/wiki/js-es5#objects)
- [Strings](https://github.com/epappas/node-dev/wiki/js-es5#strings)
    - [Strings:: Concatenations;](https://github.com/epappas/node-dev/wiki/js-es5#strings-concatenations;)
- [eval()](https://github.com/epappas/node-dev/wiki/js-es5#eval)
- [with() {}](https://github.com/epappas/node-dev/wiki/js-es5#with-)
- [if-else](https://github.com/epappas/node-dev/wiki/js-es5#if-else)
- [for-loop](https://github.com/epappas/node-dev/wiki/js-es5#for-loop)
- [for-in-loop](https://github.com/epappas/node-dev/wiki/js-es5#for-in-loop)
- [try-catch](https://github.com/epappas/node-dev/wiki/js-es5#try-catch)
- [Functions](https://github.com/epappas/node-dev/wiki/js-es5#functions)
    - [Functions:: Naming](https://github.com/epappas/node-dev/wiki/js-es5#functions-Naming)
    - [Functions:: Comments](https://github.com/epappas/node-dev/wiki/js-es5#functions-Comments)
    - [Functions:: Spacing](https://github.com/epappas/node-dev/wiki/js-es5#functions-Spacing)
    - [Functions:: Nested Functions](https://github.com/epappas/node-dev/wiki/js-es5#functions-Nested-Functions)
    - [Functions:: var inside functions](https://github.com/epappas/node-dev/wiki/js-es5#functions-var-inside-functions)
    - [Functions:: `this` keyword](https://github.com/epappas/node-dev/wiki/js-es5#functions-this-keyword)
    - [Functions:: Closures](https://github.com/epappas/node-dev/wiki/js-es5#functions-Closures)
    - [Functions:: Callbacks](https://github.com/epappas/node-dev/wiki/js-es5#functions-Callbacks)
- [Scope](https://github.com/epappas/node-dev/wiki/js-es5#Scope)
    - [Scope:: global](https://github.com/epappas/node-dev/wiki/js-es5#Scope-global)
    - [Scope:: Fear of the leak](https://github.com/epappas/node-dev/wiki/js-es5#Scope-Fear-of-the-leak)
- [Object Oriented](https://github.com/epappas/node-dev/wiki/js-es5#Object-Oriented)
    - [Object Oriented:: Hierarchy](https://github.com/epappas/node-dev/wiki/js-es5#Object-Oriented-Hierarchy)
- [Modules](https://github.com/epappas/node-dev/wiki/js-es5#Modules)
    - [Modules:: Naming](https://github.com/epappas/node-dev/wiki/js-es5#Modules-Naming)
- [Comments](https://github.com/epappas/node-dev/wiki/js-es5#Comments)
- [Deleting](https://github.com/epappas/node-dev/wiki/js-es5#Deleting)
- [Tips](https://github.com/epappas/node-dev/wiki/js-es5#Tips)
- [Tips:: Comparison](https://github.com/epappas/node-dev/wiki/js-es5#Tips-Comparison)
    - [Tips:: if (any)](https://github.com/epappas/node-dev/wiki/js-es5#Tips-if-any)
    - [Tips:: (:?)](https://github.com/epappas/node-dev/wiki/js-es5#Tips-)
    - [Tips:: && and ||](https://github.com/epappas/node-dev/wiki/js-es5#Tips--and-)
    - [Tips:: ;(function () { ... });](https://github.com/epappas/node-dev/wiki/js-es5#Tips-function----)
    - [Tips:: + + vs ++, and NaN](https://github.com/epappas/node-dev/wiki/js-es5#Tips---vs--and-NaN)
- [Whitespace](https://github.com/epappas/node-dev/wiki/js-es5#Whitespace)

### var

**Always**!

When failing to declare var, the scope of the resource sets to global. So it's
hard to reason about the resource's origin and raises security issues.

Multiple declaring `var` statements is much preferred rather than a comma
collection.

So instead of This

```JavaScript
var foo0 = 'bar0',
    foo1 = 'bar1',
    foo2 = 'bar2';
```

Prefer This

```JavaScript
var foo0 = 'bar0';
var foo1 = 'bar1';
var foo2 = 'bar2';
```

So always declare `var` it doesn't hurt

#### var:: Spacing

Try to keep things aligned, on client side a uglifier will be applied either way

```JavaScript
var foo01     = 'bar0';
var foo012    = 'bar1';
var foo0123   = 'bar2';
```
So always declare `var` it doesn't hurt

#### var:: Ordering

Try to Sort your resources alphabetically

```JavaScript
var aSmallLittlePony    = 'Pony';
var isUnicornAlive      = true;
var santaIsReal         = true;
```

### Constants

Constants even though they should be avoided and live inside a config file,
sometimes we can't do without them. So regarding naming one, please use upper
case characters with undersore as a space eg `A_CONST_VAL`

Also a constant should be never set without a comment describing its type and
purpose.

```JavaScript
/**
* This constant sets a value of something vital
*
* @type String
* @static
* @final
*/
var GOTHAM_SUPER_HERO = 'Batman';
```

The `@static` and `@final` annotations are optional

### Primitives

JavaScript has 6 primitive types;

- boolean
- null
- number
- string
- symbol (ES6)
- undefined

And 4 Primitive Wrappers

- Boolean
- Number
- String
- Symbol

Try to never use the wrappers, and in any case you are using a framework that
does, translate the value into a primitive again.

Also, **NEVER** override Primitive wrapper's prototype methods!

### Arrays

Never use an array as a key-value store. Arrays' index should always be numeric
incremental. Arrays are the equivalent List.

When the size is known beforehand and the it won't dynamically change, prefer to
preassign it.

```JavaScript
var ARRAY_SIZE = 10000;
var arr = new Array(ARRAY_SIZE);
var i;

for (i = ARRAY_SIZE; i--;) {
    arr[i] = Math.rand();
}
```

On any other case try to avoid calling `Array()` initiate as

```JavaScript
var arr = [];
```

### Objects

Simple I guess, try avoiding using `Object()` or `Object.create()` for any
initiation

```JavaScript
var obj1 = {};
var obj2 = {
    foo: 1,
    bar: 2
};
```

Try to avoid accessing properties like that

```JavaScript
obj['prop'];
```

Instead

```JavaScript
obj.prop;
```

### Strings

Nothing spetial about them, as a pure preference and asthetic, try to double
quote ("") strings on the front-end and single quote string on the back-end.
The main reason behind is that in front-end development you are messing much
with HTML where the strings there are much prefered quoted with doubles (""),
so it should be easier to spot a front-end code, and transit between JS & HTML.

#### Strings:: Concatenations;

Please avoid

```JavaScript
var str = "Lorem ipsum dolor sit amet, consectetur adipiscing elit. \
        Pellentesque blandit quam eu ex egestas vulputate. Phasellus \
        et ante id est dictum maximus id non libero. Maecenas \
        condimentum quis eros at congue";
```

Instead

```JavaScript
var str = "Lorem ipsum dolor sit amet, consectetur adipiscing elit. " +
        "Pellentesque blandit quam eu ex egestas vulputate. Phasellus " +
        "et ante id est dictum maximus id non libero. Maecenas " +
        "condimentum quis eros at congue";
```

Or when the performance doesn't matter (you are concatenating a long string, of
course the performance doesn't matter) much more prefered

```JavaScript
var str = [
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "Pellentesque blandit quam eu ex egestas vulputate. Phasellus",
    "et ante id est dictum maximus id non libero. Maecenas ",
    "condimentum quis eros at congue"
].join(" ");
```

### eval()

**NO!** Is there any other way? Are you sure? Have you double check? Have you
been advised by the elders of the internet?

If you are willing to tribute your soul and use eval(), at least make sure that
the input that you are trying to execute has been checked.

### with() {}

**NO!** What's wrong with you?

### if-else

Example

```JavaScript
if (something) {
  // ...
}
else if {
  // ...
}
else {
  // ...
}
```

Also

```JavaScript
if (loooongFoo() ||
    looonogBar()) {
  // ...
}
```

### for-loop

Fastest way to iterate over an Array

Some example of optimizing a for-loop

Prefer this for any normal case

```JavaScript
var i;
var len = arr.length;

for (i = 0; i < len; i++) { // or ++i don't care
    foo(arr[i]);
}
```

Prefer this when the order doesn't matter or you want to reverse call

```JavaScript
var i;
var len = arr.length;

for (i = len; i--;) { // mind the orrientation of i--; and not --i;
    foo(arr[i]);
}
```

### for-in-loop

Only for objects with key-value structure.

### try-catch

Well, don't rely upon try-catch. JavaScript is not java or C++, so when an
exception might happen, you can't be certain that the flow will be still in the
call stack that you assume it might be.

Example where try-catch will succeed

```JavaScript
var foo = {};

try {
    console.log(foo.bar.foo);
} catch (e) {
    console.log(e)
}
```

Example where try-catch will fail

```JavaScript
var foo = {};

function doSomethingAwesome (foo) {
    // Set timeout will cause our callback to be executed in the next tick
    // where for each loop tick of JS engine a new call-stack is generated
    // so our try-catch will never catch this exception
    setTimeout(function (foo) {
        console.log(foo.bar.foo);
    }, 1, foo);
}

try {
    doSomethingAwesome(foo);
} catch (e) {
    console.log(e)
}
```

Where it shines, only when you know that your call is synchronous. Best example
is `JSON.parse()`

### Functions

Function is a great chapter in JavaScript. Using them properly it will be your
best mate, underestimate them and you will be keep shooting your foot.

#### Functions:: Naming

As usual the style is a camelCase with the first letter always lower case.

```JavaScript
function mySuperDuper (args) {
    // magic goes here
}
```

**Always** assign a name to a function

Never This

```JavaScript
var foo = function () {

};
```

Instead

```JavaScript
var foo = function foo () {
    // magic here
};
var obj = {
    foo: function foo () {
        // magic here
    }
};

function foo () {
    // magic here
}
```

#### Functions:: Comments

**NEVER, NEVER** create a function with not a single description (closures are
an exception)

As a rule we should be following the
[YUIDoc](http://yui.github.io/yuidoc/syntax/index.html)

```JavaScript
/**
 * Returns this model's attributes as...
 *
 * @method toJSON
 * @return {Object} Copy of ...
 */
 toJSON: function toJSON () {
```

#### Functions:: Spacing

For redability a space after the function name, and the last parenthesis should
be used.

So instead of this

```JavaScript
function foo(arg){
```

Prefer the following

```JavaScript
function foo (arg) {
```

Also mind the first bracket should be in the same line as the function name,
same applies to closures as well.

#### Functions:: Nested Functions

Sure! but comes with a cost, never create a function within a block that doesn't
own a scope.

So instead of this

```JavaScript
if (foo) {
    bar = function bar() {
    };
}
```

Prefer this

```JavaScript
if (foo) {
    bar = someWrapHelper.bind(null);
}
```

Also this is valid

```JavaScript
function foo () { // foo has a scope that wraps bar()
    var bar = function bar () {
    };
}
```

#### Functions:: var inside functions

**Always** declare your resources at the top, even if you have to define them \
as `undefined`

**Never** this

```JavaScript
function foo () {
    if (any) {
        var foo = 1;
    }
    else {
        var foo = 2;
    }
}
```

Instead

**Never** this

```JavaScript
function foo () {
    var foo;

    if (any) {
        foo = 1;
    }
    else {
        foo = 2;
    }
}
```

The main reason behind is memory security, when a `var` is defined in a block
that doesn't owns a scope, the the variable is accessible (but with an undefined
value) in the whole scope. As a result in edge cases memory leaks and value
leaks occur.

#### Functions:: `this` keyword

Prefer `this` in functions that you know they belong as methods to a class, try
to avoid it's use in any other case.

Try not to 'globilize' any `this`, in most cases it will cause a memory leak.

Bad

```JavaScript
function foo () {
    this.bar = 'foobar'; // rather prefer using var
}
```

Good

```JavaScript
MyAwesomeClass.prototype.foo = function foo () {
    this.bar = 'foobar'; // bar is now a resource of MyAwesomeClass's instance
};
```

Common case A: Cleaner

```JavaScript
MyAwesomeClass.prototype.foo = function foo () {
    // MIND!! self is an alias for window, if var is missed dragons will eat
    // your soul
    var self = this;

    asyncCall(function () {
        // JS Engine needs to carry the pointer of self to this scope.
        // You don't know how small self is, or when this callback
        //  will be called. But this approach is IE8 friendly
        self.bar = 'foobar';
    });
};
```
Common case B: Solid scope between two functions

```JavaScript
MyAwesomeClass.prototype.foo = function foo () {
    asyncCall(function () {
        // This callback is already assigned to the scope that belongs to,
        // any reference to this will be faster to the first case,
        // calling .bind might case minor performance issues (only recognizable
        // in graphics computation)
        // Also bind is not always secure, if asyncCall() doesn't respect JS
        // it might override your reference
        this.bar = 'foobar';
    }.bind(this));
};
```

Edge case C: Scope wrapping and naming

```JavaScript
MyAwesomeClass.prototype.foo = function foo () {
    (function __scoping (self) {
        // isolated scope, creating a new function is cheaper than .bind()
        // ugly and should be avoided, unless performance is critical
        asyncCall(function () {
            self.bar = 'foobar';
        });
    })(this);
};
```

Edge case D: Providing scope as argument, prefer this when possible

```JavaScript
MyAwesomeClass.prototype.foo = function foo () {
    // asyncCall === setTimeout or setImmediate or process.nextTick
    // provide target scope as an argument, no special scope has to be created
    // neither funky syntax has to be placed
    asyncCall(function (awesomeClass) {
        awesomeClass.bar = 'foobar';
    }, this);
};
```

#### Functions:: Closures

Sure! But as abstracted above, when a function is created a pointer to its
parent scope is created, among with a pointer to any resource that is used
inside its body. Sometimes she even keeps references to potential resources not
explicitly used in its body.

So a very preferred way

```JavaScript
function main (monster) {
    monster.eat = eatBehavior(a, b);
}

function eatBehavior (a, b) {
    return function () {
        return a, b;
    };
}
```

#### Functions:: Callbacks

Always follow the rule `callback(err, result)`

Always check if user has provide you with a callback function

you may do that with multiple ways

Have a check before each call

```JavaScript
function foo (args, callback) {
    // magic here
    if (callback) { // to be 100% certain do typeof callback === 'function'
        callback(err, result);
    }
}
```
Pre-validate callbacks value

```JavaScript
function foo (args, callback) {
    callback = callback || voidFn;
    // magic here
    callback(err, result);
}

function voidFn () {
    // Silence is endless here
}
```

Both styles are ok

There is also

```JavaScript
function foo (args, callback) {
    // magic here
    callback && callback(err, result);
}
```

But such style doesn't promote any readability, and will be hard to be adopted
by any newcomer

### Scope

The hell and heaven of JavaScript. Never rely on a global scope, always
explicitly define global variables, eg window, $, jQuery, etc

#### Scope:: global

Avoid defining anything in the global scope. Any resource should be injected
and being able to configure on demand.

#### Scope:: Fear of the leak

Example of memory leak

```JavaScript
function loopOver (inStream, callback) {
    var buffer = inStream.pop();
    // do something with buffer
    if (the('sky').is('blue')) {
        return loopOver(inStream, callback);
    }
    callback(null, buffer);
}
```

In the example above `loopOver()` keeps a reference to the created buffer. To
resolve that, try to force loopOver to be executed in the next tick and wrap its
scope.

```JavaScript
function loopOver (inStream, callback) {
    var buffer = inStream.pop();
    // do something with buffer
    if (the('sky').is('blue')) {
        async(function (inStream, callback) {
            loopOver(inStream, callback);
        }, inStream, callback);
        return;
    }
    async(callback, null, buffer);
}
```

### Object Oriented

OOP in JavaScript is a paradigm that most cases is not the best or the only
approach to take. Where it shines the most is when you need to provide scoped
helpers, and domain specific methods. Where it should be avoided is in cases of
fast data manipulation, IO flows or anywhere where a module seems an easier
approach than a class.

#### Object Oriented:: Hierarchy

Should be avoided! In JavaScript when a class needs to inherit a functionality
most often a composition is much preferred.

So this should be avoided

```JavaScript
function Foo () {
    Bar.call(this);
}

inherit(Foo, Bar);
```

But this should be preferred

```JavaScript
function Foo (bar) {
    this.bar = bar;
}

Foo.prototype.barFn = function barFn () {
    this.bar.barFn();
};
```

### Modules

Modules as a first glance, to a non experienced JavaScript dev, seems very
similar to the prototype approach (OOP). Their main difference is Modules should
refer to the prototype of their constructor, or they may not have a constructor
at all.

The best scenario when to use this approach instead of OOP, is when you have
packed a feature, and you wish to export it as a library module.

Example

```JavaScript
// yuuidoc here
function MyModuleLib (args) {
    var config = args.config;

    // yuuidoc here
    var foo = function foo () {
        return config.bar + 123;
    };
    // either
    function foo () {
        return config.bar + 123;
    }

    return {
        foo: foo
    };
}
```

#### Modules:: Naming

Modules Names always start with capital and continue with camelCase

### Comments

Basically try to keep up with
[YUIDoc](http://yui.github.io/yuidoc/syntax/index.html#class)

### Deleting

Well, acceptable but not preferred. Deleting a resource doesn't deallocate the
pointer and the value from the memory. The JS engine marks the resource as
deleted and garbage collects it when is able. So generating large disposable
elements with a hope that they will be deallocated upon `delete` call is a
pitfall.

Alternatives and acceptable ways are to mark resources as `undefined` or `null`

In case of deleting a property in order to hide it from a stringify method,
marking it as `undefined` should have the same result. Otherwise implement a
Translator helper, performance wise `delete` is slow either way.

### Tips

### Tips:: Comparison

Always use `===` to verify, unless you know what you are doing

#### Tips:: if (any)

Prefer `if (any)` statement to check if `any` has any profitable value.
`if (any)` checks against

- null
- undefined
- ''
- 0
- false

But it doesn't succeed against

- '0'
- []
- {}

#### Tips:: (:?)

Prefer this statement on trivial conditions

Example

```JavaScript
if (val) {
  return foo();
} else {
  return bar();
}
```

Preference

```JavaScript
return val ? foo() : bar();
```

#### Tips:: && and ||

Prefer value checking as the following example

```JavaScript
var obj = val1 || val2;
var str = person && person.name || '';
```

Prefer deep property checking, before value checking

Example

```JavaScript
if (person.addr[i].name) {
```

Preference

```JavaScript
if (person && person.addr && person.addr[i] && person.addr[i].name) {
```

#### Tips:: ;(function () { ... });

On front-end always start your modules with a semicolon and the scope function
wrapped in parenthesis. This should guard you against function becoming an
argument when two files with immediate function calls  are concatenated

#### Tips:: + + vs ++, and NaN

A `+obj.value` will cast `obj.value` to be numeric, so `2 + +obj.value` will
make a simple addition. Carefull if `+obj.value` can't be cast into a numeric
type, then `NaN` will be returned. Exceptions will not be thrown. And `NaN` is
a `number` type, so any calculation with `NaN` will result `NaN`

### Whitespace

- 4 space tab
- Never use (\t) tabs
- always use Unix line endings (\n) instead of \r\n
- space before parenthesis, except on function calls (`foo(args);`)
- space before brackets
- space after for, while, if, switch statements
