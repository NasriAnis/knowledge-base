ownership manages data present into the heap.

## Rules

- Each value in Rust has an _owner_.
- There can only be one owner at a time.
- When the owner goes out of scope, the value will be dropped.

## Scope and cleaning the heap

### Variable scope

A _scope_ is the range within a program for which an item is valid, for example :

```
{                      // s is not valid here, since it's not yet declared
	let s = "hello";   // s is valid from this point forward

	// do stuff with s
}                      // this scope is now over, and s is no longer valid
```

there the variable `s` is a string literal and the value `hello` is hard-coded into the read-only data (`.rodata`) of the program, this is inconvenient when we don't know what string we could use when running the problem (user input for example). it is more convenient to use the `String` type

### The string type

contrary to other type that are stored into the stack (popped in and popped out when their scope is over since they re known in size) the `String` type is stored into the heap. To explore how Rust knows when to clean up data stored into the heap the `String` type is perfect.

This type manages data allocated on the heap and as such is able to store an amount of text that is unknown to us at compile time.

```
let mut s = String::from("hello");

s.push_str(", world!"); // push_str() appends a literal to a String

println!("{s}"); // this will print `hello, world!`
```

---

In the case of a string literal, we know the contents at compile time, so the text is hardcoded directly into the final executable. This is why string literals are fast and efficient. But these properties only come from the string literal’s immutability.

With the `String` type, in order to support a mutable, growable piece of text, we need to allocate an amount of memory on the heap, unknown at compile time, to hold the contents. This means:

- The memory must be requested from the memory allocator at runtime.
- We need a way of returning this memory to the allocator when we’re done with our `String`.

That first part is done by us: When we call `String::from`, its implementation requests the memory it needs.

The memory is automatically returned once the variable that owns it goes out of scope.
```
{
	let s = String::from("hello"); // s is valid from this point forward

	// do stuff with s
}                                  // this scope is now over, and s is no
								   // longer valid
```

When a variable goes out of scope, Rust calls a special function for us. This function is called `drop`, and it’s where the author of `String` can put the code to return the memory. Rust calls `drop` automatically at the closing curly bracket.

## Move

when we copy a normal stack variable into another the data is copied and the two find themselves into the stack :

```
let x = 4;
let y = x
```

x and y both have the same value, there the value is duplicated, but when its a `String` type or any heap data allocation :

```
let x = String::from("hello");
let y = x
```

the data is not copied into a new place into the heap, the data information as pointer, size, length are given to y, after that x is no longer valid. (because when the scope end we cant free the same place pointed by two different variables its like freeing a freed memory location) :

![](../../Files/Attachments/Pasted%20image%2020260429112256.png)

In addition, there’s a design choice that’s implied by this: Rust will never automatically create “deep” copies of your data. Therefore, any _automatic_ copying can be assumed to be inexpensive in terms of runtime performance.

---

The inverse of this is true for the relationship between scoping, ownership, and memory being freed via the `drop` function as well. When you assign a completely new value to an existing variable, Rust will call `drop` and free the original value’s memory immediately. Consider this code, for example:

```
    let mut s = String::from("hello");
    s = String::from("ahoy");

    println!("{s}, world!");
```

![](../../Files/Attachments/Pasted%20image%2020260429112931.png)

## Clone

If we _do_ want to deeply copy the heap data of the `String`, not just the stack data, we can use a common method called `clone`.

```
    let s1 = String::from("hello");
    let s2 = s1.clone();

    println!("s1 = {s1}, s2 = {s2}");
```

When you see a call to `clone`, you know that some arbitrary code is being executed and that code may be expensive. It’s a visual indicator that something different is going on.

## Copy

Data on the stack are copied :

```
let x = 5;
let y = x
```

the data there is copied because `i32` implements the `Copy` trait. It is not about "being on the stack": all integers, floats, `bool`, `char`, and tuples/arrays made only of `Copy` types are copied; a type that does not implement `Copy` is moved even if it lives on the stack.

## Ownership and functions

The mechanics of passing a value to a function are similar to those when assigning a value to a variable. Passing a variable to a function will move or copy, just as assignment does.

```
fn main() {
    let s = String::from("hello");  // s comes into scope

    takes_ownership(s);             // s's value moves into the function...
                                    // ... and so is no longer valid here

    let x = 5;                      // x comes into scope

    makes_copy(x);                  // Because i32 implements the Copy trait,
                                    // x does NOT move into the function,
                                    // so it's okay to use x afterward.

} // Here, x goes out of scope, then s. However, because s's value was moved,
  // nothing special happens.

fn takes_ownership(some_string: String) { // some_string comes into scope
    println!("{some_string}");
} // Here, some_string goes out of scope and `drop` is called. The backing
  // memory is freed.

fn makes_copy(some_integer: i32) { // some_integer comes into scope
    println!("{some_integer}");
} // Here, some_integer goes out of scope. Nothing special happens.
```

in order for `s` to keep into scope in main we can do this : `takes_ownership(s.clone());`

## Return values and scope

Returning values can also transfer ownership :

```rust
fn main() {
    let s1 = gives_ownership();        // gives_ownership moves its return
                                       // value into s1

    let s2 = String::from("hello");    // s2 comes into scope

    let s3 = takes_and_gives_back(s2); // s2 is moved into
                                       // takes_and_gives_back, which also
                                       // moves its return value into s3
} // Here, s3 goes out of scope and is dropped. s2 was moved, so nothing
  // happens. s1 goes out of scope and is dropped.

fn gives_ownership() -> String {       // gives_ownership will move its
                                       // return value into the function
                                       // that calls it

    let some_string = String::from("yours"); // some_string comes into scope

    some_string                        // some_string is returned and
                                       // moves out to the calling
                                       // function
}

// This function takes a String and returns a String.
fn takes_and_gives_back(a_string: String) -> String {
    // a_string comes into
    // scope

    a_string  // a_string is returned and moves out to the calling function
}
```

it is annoying this way it takes every time ownership, however there is other ways to prevent this it is to use `references`.
