Rust has a number of features that allow you to manage your code’s organization, including which details are exposed, which details are private, and what names are in each scope in your programs. 

These features, sometimes collectively referred to as the _module system_, include:

- **Packages**: A Cargo feature that lets you build, test, and share crates
- **Crates**: A tree of modules that produces a library or executable
- **Modules and use**: Let you control the organization, scope, and privacy of paths
- **Paths**: A way of naming an item, such as a struct, function, or module

## Packages and crates

#### Crate

A **crate** is the smallest unit of compilation in Rust — it's what the compiler operates on at a time. There are two kinds:

- **Binary crate** (`main.rs`) — compiles to an executable
- **Library crate** (`lib.rs`) — compiles to a reusable library (no `main`)

A crate has a **crate root**: the source file the compiler starts from (`src/main.rs` or `src/lib.rs`).

#### Package

A **package** is a bundle of one or more crates, defined by a single `Cargo.toml`. It's what you create when you run `cargo new`.

Rules a package must follow:

- It can contain **at most one library crate**
- It can contain **any number of binary crates** (in `src/bin/`)
- It must contain **at least one crate** (either kind)

#### Concrete example

```
my-project/
├── Cargo.toml          ← defines the package
├── src/
│   ├── main.rs         ← binary crate root (named "my-project")
│   ├── lib.rs          ← library crate root (named "my-project")
│   └── bin/
│       └── tool.rs     ← another binary crate (named "tool") with its own main
						  run with `cargo run --bin tool`
```

This package contains **3 crates**: one library and two binaries.

#### The short version

| Concept     | Defined by         | What it is                                  |
| ----------- | ------------------ | ------------------------------------------- |
| **Crate**   | A root source file | Single compilation unit (binary or library) |
| **Package** | `Cargo.toml`       | A collection of crates with metadata        |

So when you `cargo add serde`, you're adding a **package** as a dependency — but what gets compiled and linked into your project is serde's **library crate**. The terms are often used loosely/interchangeably in conversation, but that's the precise distinction.

## Modules

Paths : allow to name items (functions, structs, and enums)
`use` : bring items into scope through the path
`pub` : make items public

### Modules

modules allow us to organize related code into the same block :

```
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}

        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}

        fn serve_order() {}

        fn take_payment() {}
    }
}
```

```
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

### Cheat Sheet

Crate root : `main.rs` or `lib.rs`
Path to code inside a module : we use the `::` to navigate
pub vs private : using the `pub` before `mod` makes it public
bringing `mod` into scope : `use` keyword followed by the path

Declaring modules : `mod`, then the compiler search for  
- Inline, within curly brackets that replace the semicolon following `mod <name>`
- In the file `src/<mod-created>.rs`
- In the file `src/<mod-created>/mod.rs`

Declaring sub modules : using `mod` inside `mod` blocks
- Inline, directly following `mod <name>`, within curly brackets instead of the semicolon
- In the file `src/<parent-module>/<mod-name>.rs`
- In the file `src/<parent-module>/<mod-name>/mod.rs`

## Paths

there is two way to do this, by the absolute path or the relative path, when using the absolute we begin our path with `crate` (`lib.rs` or `main.rs`).

Modules are per default private to their parent modules, so when we have a module of a module we have to specify `pub` if it is used elsewhere.

```
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

### Relative path with `super`

We can construct relative paths that begin in the parent module, rather than the current module or the crate root, by using `super` at the start of the path.

```
fn deliver_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::deliver_order();
    }

    fn cook_order() {}
}
```

### `pub` structs and enums

If we use `pub` before a struct definition, we make the struct public, but the struct’s fields will still be private. We can make each field public or not on a case-by-case basis.

```
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,
        seasonal_fruit: String,
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    // Order a breakfast in the summer with Rye toast.
    let mut meal = back_of_house::Breakfast::summer("Rye");
    // Change our mind about what bread we'd like.
    meal.toast = String::from("Wheat");
    println!("I'd like {} toast please", meal.toast);

    // The next line won't compile if we uncomment it; we're not allowed
    // to see or modify the seasonal fruit that comes with the meal.
    // meal.seasonal_fruit = String::from("blueberries");
}
```

since the `seasonal_fruits` is private we had to implement the `summer` function in order o populate this field that cant be access from `eat_at_restaurent` function.


In contrast, if we make an `enum` public, all of its variants are then public. We only need the `pub` before the `enum` keyword

```
mod back_of_house {
    pub enum Appetizer {
        Soup,
        Salad,
    }
}

pub fn eat_at_restaurant() {
    let order1 = back_of_house::Appetizer::Soup;
    let order2 = back_of_house::Appetizer::Salad;
}
```

Note that : the default for enum variants is to be public

## use

`use` only creates the shortcut for the particular scope in which the `use` occurs. We can also provide new names for what we bring into scope using the `as` keyword.

```
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result {
    // --snip--
}

fn function2() -> IoResult<()> {
    // --snip--
}
```


When we bring a name into scope with the `use` keyword, the name is private to the scope into which we imported it. To enable code outside that scope to refer to that name as if it had been defined in that scope, we can combine `pub` and `use`.

```
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

like this `hosting` is exported but not with `front_of_house` being public to other modules.


We can also nest paths together :

```
// --snip--
use std::cmp::Ordering;
use std::io;
// --snip--

// --snip--
use std::{cmp::Ordering, io};
// --snip--

------------------------------------

use std::io;
use std::io::Write;

use std::io::{self, Write};
```


or import everything using the `*` operator :

```
use std::collections::*;
```
