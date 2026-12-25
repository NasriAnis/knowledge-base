To define a function in the context of a struct we use the `impl` keyword followed the Struct name, Everything inside the `impl` is defined in the context of one Struct type. We then declare a function inside the `impl`.

Inside the function signature we use `self`, methods should have as first parameter `&self` short for `self: &Self`. Within an `impl` block, the type `Self` is an alias for the type that the `impl` block is for. (If we wanted to change the instance that we’ve called the method on as part of what the method does, we’d use `&mut self` as the first parameter.)

We then access the method using the `method syntax` : 

```
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    println!(
        "The area of the rectangle is {} square pixels.",
        rect1.area()
    );
}
```

### Getters

**The problem: you want controlled access to a field**

In Rust, struct fields can be either private (default, only accessible within the same module) or public (`pub`). Sometimes you want a field to be readable from outside the struct but not directly writable. If you make the field `pub`, anyone can both read _and_ write to it — no control.

**The solution: a getter method**

You keep the field _private_ but expose a _public method_ with the same name that just returns the value:

```rust
struct Rectangle {
    width: u32,  // private field
    height: u32,
}

impl Rectangle {
    pub fn width(&self) -> u32 {  // public getter
        self.width
    }
}
```

Now from outside the module, you can _read_ the width via `rect.width()`, but you can't do `rect.width = 10` because the field itself is private. **Read-only access** — exactly what you want.

## More parameters

We can add parameters for the methods like in this example :

```
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool { // created new method
												    // with a second parameter
        self.width > other.width && self.height > other.height
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    let rect3 = Rectangle {
        width: 60,
        height: 45,
    };

    println!("Can rect1 hold rect2? {}", rect1.can_hold(&rect2)); // second
																  // parameter
																  // passed
    println!("Can rect1 hold rect3? {}", rect1.can_hold(&rect3));
}
```

## Associated functions

All functions defined within an `impl` block are called _associated functions_ because they’re associated with the type named after the `impl`.

We can define associated functions that don’t have `self` as their first parameter (and thus are not methods) because they don’t need an instance of the type to work with.

We’ve already used one function like this: the `String::from` function that’s defined on the `String` type.

Associated functions that aren’t methods are often used for constructors that will return a new instance of the struct.

```
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn square(size: u32) -> Self {
        Self {
            width: size,
            height: size,
        }
    }
}

fn main() {
    let sq = Rectangle::square(3);
}
```

that makes it easier to create a square `Rectangle` rather than having to specify the same value twice.

To call this associated function, we use the `::` syntax with the struct name; `let sq = Rectangle::square(3);` is an example. This function is namespaces by the struct: The `::` syntax is used for both associated functions and namespaces created by modules.

## Multiple impl blocks

it is possible :

```
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

impl Rectangle {
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}
```

## List of methods

`.as_bytes()` =  view a `String` as a slice of bytes (`&[u8]`).
`.iter()` = create an iterator over an array of bytes : `for (i, &item) in bytes.iter().enumerate()`
`.enumerate()` = wraps the result of `iter` and returns each element as part of a tuple instead. The first element of the tuple returned from `enumerate` is the index, and the second element is a reference to the element.
