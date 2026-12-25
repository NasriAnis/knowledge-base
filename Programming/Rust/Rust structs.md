defining, declaring and accessing a struct :

```
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}

fn main() {
    let mut user1 = User {
        active: true,
        username: String::from("someusername123"),
        email: String::from("someone@example.com"),
        sign_in_count: 1,
    };

    user1.email = String::from("anotheremail@example.com"); // changing the email field
}
```

 function that returns a `User` instance with the given email and username. The `active` field gets the value `true`, and the `sign_in_count` gets a value of `1` :

```
fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username: username,
        email: email,
        sign_in_count: 1,
    }
}
```

but having to repeat the `email` and `username` field names and variables is a bit tedious. If the struct had more fields, repeating each name would get even more annoying. we can use the `field init shorthand` syntax :

```
fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username,
        email,
        sign_in_count: 1,
    }
}
```


## Note :

In the `User` struct definition, we used the owned `String` type rather than the `&str` string slice type. This is a deliberate choice because we want each instance of this struct to own all of its data and for that data to be valid for as long as the entire struct is valid.

It’s also possible for structs to store references to data owned by something else, but to do so requires the use of _lifetimes_, a Rust feature that we’ll discuss in Chapter 10. Lifetimes ensure that the data referenced by a struct is valid for as long as the struct is. Let’s say you try to store a reference in a struct without specifying `lifetimes`.

```
struct User {
    active: bool,
    username: &str,
    email: &str,
    sign_in_count: u64,
}

fn main() {
    let user1 = User {
        active: true,
        username: "someusername123",
        email: "someone@example.com",
        sign_in_count: 1,
    };
}
```

```
$ cargo run
   Compiling structs v0.1.0 (file:///projects/structs)
error[E0106]: missing lifetime specifier
 --> src/main.rs:3:15
  |
3 |     username: &str,
  |               ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
1 ~ struct User<'a> {
2 |     active: bool,
3 ~     username: &'a str,
  |

error[E0106]: missing lifetime specifier
 --> src/main.rs:4:12
  |
4 |     email: &str,
  |            ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
1 ~ struct User<'a> {
2 |     active: bool,
3 |     username: &str,
4 ~     email: &'a str,
  |

For more information about this error, try `rustc --explain E0106`.
error: could not compile `structs` (bin "structs") due to 2 previous errors
```

## Struct update syntax

```
fn main() {
    // --snip--

    let user2 = User {
        active: user1.active,
        username: user1.username,
        email: String::from("another@example.com"),
        sign_in_count: user1.sign_in_count,
    };
}

#or 

fn main() {
    // --snip--

    let user2 = User {
        email: String::from("another@example.com"),
        ..user1
    };
}
```

the `..`  specifies that the remaining fields not explicitly set should have the same value as the fields in the given instance.

It's not a shallow "copy all fields" — it **moves or copies each field individually**, following the same ownership rules as normal assignments.

|Field|Type|What happens|
|---|---|---|
|`username`|`String`|**Moved** into `user2`|
|`email`|`String`|**Not used** from `user1` (you provided a new one)|
|`active`|`bool`|**Copied** (`Copy` trait)|
|`sign_in_count`|`u64`|**Copied** (`Copy` trait)|

```
let user2 = User {
    email: String::from("new@example.com"),
    ..user1
};

// ❌ user1 — compiler error, partially moved
// ❌ user1.username — moved into user2
// ✅ user1.email — you provided a NEW string for user2's email,
//                  so user1.email was never touched
// ✅ user1.active — bool is Copy, still valid
// ✅ user1.sign_in_count — u64 is Copy, still valid
```

In this example, we can no longer use `user1` after creating `user2` because the `String` in the `username` field of `user1` was moved into `user2`.

## Tuple structs

Rust supports `tuple structs` :

```
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
}
```

Unlike tuples, tuple structs require you to name the type of the struct when you destructure them. For example, we would write `let Point(x, y, z) = origin;` to destructure the values in the `origin` point into variables named `x`, `y`, and `z`.

## Unit-like structs

We can have structures that don't have any field, these are called unit type structs because they behave similarly to `()` mentioned in tuples.

```
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
}
```

Unit-like structs can be useful when you need to implement a trait on some type but don’t have any data that you want to store in the type itself.

Traits will be discussed later.

## Derived traits and dbg!

Fr debugging purpose :

```
#[derive(Debug)] // specify functionality to print out debugging information
                 // make that functionality available for our struct
                 // we add the attribute befre the struct
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    println!("rect1 is {rect1:?}"); // :? specifier tells pruintln to use an
                                    //  output format called Debug
}
```

output :

```
rect1 is Rectangle { width: 30, height: 50 }
```

The `Debug` trait enables us to print our struct in a way that is useful for developers so that we can see its value while we’re debugging our code.

we can also use the following  `{:#?}` instead of `{:?}`, the output :

```
rect1 is Rectangle { 
	width: 30, 
	height: 50, 
}
```

### `dbg` macro usage

Another way to print out a value using the `Debug` format is to use the [`dbg!` macro](https://doc.rust-lang.org/std/macro.dbg.html), which takes ownership of an expression (as opposed to `println!`, which takes a reference), prints the file and line number of where that `dbg!` macro call occurs in your code along with the resultant value of that expression, and returns ownership of the value.

```
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let scale = 2;
    let rect1 = Rectangle {
        width: dbg!(30 * scale),
        height: 50,
    };

    dbg!(&rect1);
}
```

We can put `dbg!` around the expression `30 * scale` and, because `dbg!` returns ownership of the expression’s value, the `width` field will get the same value as if we didn’t have the `dbg!` call there. We don’t want `dbg!` to take ownership of `rect1`, so we use a reference to `rect1` in the next call. Here’s what the output of this example looks like:

```
[src/main.rs:10:16] 30 * scale = 60
[src/main.rs:14:5] &rect1 = Rectangle {
    width: 60,
    height: 50,
}
```

In addition to the `Debug` trait, Rust has provided a number of traits for us to use with the `derive` attribute that can add useful behavior to our custom types. Those traits and their behaviors are listed in [Appendix C](https://doc.rust-lang.org/book/appendix-03-derivable-traits.html).
