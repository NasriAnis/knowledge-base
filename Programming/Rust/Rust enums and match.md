enums are defined using the `enum` key word :

```
enum IpAddrKind {
	V4,
	V6,
}

struct IpAddr {
	kind: IpAddrKind,
	address: String,
}

let home = IpAddr {
	kind: IpAddrKind::V4,
	address: String::from("127.0.0.1"),
};

let loopback = IpAddr {
	kind: IpAddrKind::V6,
	address: String::from("::1"),
};
```

enums can also take values and methods :

```
fn main() {
    enum Message {
        Quit,
        Move { x: i32, y: i32 },
        Write(String),
        ChangeColor(i32, i32, i32),
    }

    impl Message {
        fn call(&self) {
            // method body would be defined here
        }
    }

    let m = Message::Write(String::from("hello"));
    m.call();
}
```

there it took a value of a struct type :

```
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

## Enums vs structs

### The Core Difference

| Struct         | Enum                                     |                                       |
| -------------- | ---------------------------------------- | ------------------------------------- |
| **Represents** | A thing with multiple fields **at once** | One of several **possible variants**  |
| **Data**       | All fields always exist                  | Only the active variant's data exists |
| **Use case**   | Grouping related data together           | Expressing mutually exclusive states  |

Think of it this way:

- **Struct** → "A user _has_ a name, an age, and an email"
- **Enum** → "A packet is _either_ a SYN, ACK, or DATA — never all three at once"

---
### Basic Enum vs Struct

```rust
// Struct: ALL fields exist simultaneously
struct Point {
    x: f64,
    y: f64,
}

// Enum: only ONE variant is active at a time
enum Direction {
    North,
    South,
    East,
    West,
}
```

---

### The Killer Feature: Enums Can Carry Data Per Variant

This is what makes Rust enums radically more powerful than enums in C or most other languages. Each variant can hold **different types and amounts of data**:

```rust
enum Message {
    Quit,                          // no data
    Move { x: i32, y: i32 },      // named fields (like a struct)
    Write(String),                 // single value
    ChangeColor(u8, u8, u8),       // tuple of values
}
```

You **cannot** do this with a struct — a struct always has all its fields. An enum says "it's exactly one of these shapes."

---

### Pattern Matching with `match`

Enums are designed to be used with `match` — this is where they truly shine:

```rust
fn handle_message(msg: Message) {
    match msg {
        Message::Quit => println!("Quitting"),
        Message::Move { x, y } => println!("Moving to ({}, {})", x, y),
        Message::Write(text) => println!("Writing: {}", text),
        Message::ChangeColor(r, g, b) => println!("Color: #{:02X}{:02X}{:02X}", r, g, b),
    }
}
```

The compiler **forces** you to handle every variant. Miss one → compile error. This is exhaustiveness checking and it prevents entire classes of bugs.

---

### Real-World Scenarios

#### 1. Network Packet Parsing (relevant to your raw sockets project)

```rust
enum Packet {
    Icmp { type_: u8, code: u8, payload: Vec<u8> },
    Tcp  { src_port: u16, dst_port: u16, flags: u8, payload: Vec<u8> },
    Udp  { src_port: u16, dst_port: u16, payload: Vec<u8> },
    Unknown(Vec<u8>),
}

fn process(pkt: Packet) {
    match pkt {
        Packet::Icmp { type_, code, .. } => {
            println!("ICMP type={} code={}", type_, code);
        }
        Packet::Tcp { src_port, dst_port, flags, .. } => {
            println!("TCP {}→{} flags=0x{:02X}", src_port, dst_port, flags);
        }
        Packet::Udp { src_port, dst_port, .. } => {
            println!("UDP {}→{}", src_port, dst_port);
        }
        Packet::Unknown(raw) => {
            println!("Unknown proto, {} bytes", raw.len());
        }
    }
}
```

A struct can't model this — a TCP packet and an ICMP packet have completely different layouts.

---

#### 2. `Option<T>` — Rust's null replacement

`Option` is just a built-in enum:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

```rust
fn find_port(service: &str) -> Option<u16> {
    match service {
        "http"  => Some(80),
        "https" => Some(443),
        "ssh"   => Some(22),
        _       => None,
    }
}

// Compiler FORCES you to handle the None case
match find_port("ftp") {
    Some(port) => println!("Port: {}", port),
    None       => println!("Unknown service"),
}
```

No null pointer dereferences. Ever. The type system prevents it.

---

#### 3. `Result<T, E>` — Error handling

Also just an enum:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

```rust
#[derive(Debug)]
enum ParseError {
    InvalidMagic,
    TruncatedHeader,
    UnsupportedVersion(u8),
}

fn parse_header(buf: &[u8]) -> Result<Header, ParseError> {
    if buf.len() < 7 {
        return Err(ParseError::TruncatedHeader);
    }
    if &buf[0..4] != b"\x7fELF" {
        return Err(ParseError::InvalidMagic);
    }
    if buf[6] != 1 { // ELF version is always 1
        return Err(ParseError::UnsupportedVersion(buf[6]));
    }
    Ok(Header { /* ... */ })
}

match parse_header(&data) {
    Ok(hdr)                            => println!("Parsed: {:?}", hdr),
    Err(ParseError::InvalidMagic)      => eprintln!("Not an ELF file"),
    Err(ParseError::TruncatedHeader)   => eprintln!("Buffer too small"),
    Err(ParseError::UnsupportedVersion(v)) => eprintln!("Version {} not supported", v),
}
```

---

#### 4. State Machines (great for exploit dev / protocol impl)

```rust
enum ConnectionState {
    Closed,
    SynSent { seq: u32 },
    Established { seq: u32, ack: u32 },
    FinWait { last_seq: u32 },
}

fn next_state(state: ConnectionState, event: &str) -> ConnectionState {
    match (state, event) {
        (ConnectionState::Closed, "connect")       => ConnectionState::SynSent { seq: 1000 },
        (ConnectionState::SynSent { seq }, "synack") => ConnectionState::Established { seq, ack: seq + 1 },
        (ConnectionState::Established { seq, .. }, "close") => ConnectionState::FinWait { last_seq: seq },
        (s, _) => s, // stay in current state on unknown events
    }
}
```

This is impossible to represent cleanly with structs — the data that _exists_ depends on the _state_.

---

### Quick Summary

```
When you know what fields exist → Struct
When you need to express "one of these possibilities" → Enum

Struct = Product type  (A AND B AND C)
Enum   = Sum type      (A OR  B OR  C)
```

The combination of **data-carrying variants** + **exhaustive `match`** is what makes Rust enums a proper algebraic data type — much closer to Haskell/OCaml than to C enums. Once it clicks, you'll find yourself reaching for enums constantly.

## Option

this is defined by the standard library :

```
enum Option<T> {// the <t> is a generic type indicator
    None,
    Some(T),
}
```

usage :

```
fn find_port(service: &str) -> Option<u16> {
    if service == "http" {
        Some(80)   // ← "yes I found it, and the value is 80"
    } else {
        None       // ← "nothing found"
    }
}

match find_port("http") {
    Some(port) => println!("{}", port),  // ← port is now a plain u16, unwrapped
    None       => println!("not found"),
}
```

```
let some_number = Some(5);
let some_char = Some('e');
let absent_number: Option<i32> = None; // even for none the type shoud be specified
```

`Option` handles **the absence of a value** in general. That includes:

- **Not found** — searched for something and it doesn't exist
- **Not yet set** — a field that hasn't been initialized yet
- **Optional input** — a function parameter that may or may not be provided
- **Failed conversion** — parsing a string into a number that might not be valid
- **End of a sequence** — like reading the next item from an iterator that might be exhausted

The "null" comparison is just because in languages like C, `NULL` was the only tool people had for all of these situations. Rust replaces all of them with `Option` — but more importantly it makes the _possibility of absence_ visible in the type itself, so you're forced to handle it instead of forgetting and crashing.

This is the deepest point in that chapter. In C:

```c
int *p = NULL;  // compiles fine
int y = *p;     // crashes at runtime
```

In Rust `Option<i8>` and `i8` are **completely different types**. The compiler refuses to let you treat them the same:

```rust
let x: i8 = 5;
let y: Option<i8> = Some(5);
x + y  // COMPILE ERROR — you must unwrap y first
```

The key rule: **if a variable's type is not `Option<T>`, it is guaranteed to never be null.** No checking needed. The possibility of absence is encoded in the type itself.

In other words, you have to convert an `Option<T>` to a `T` before you can perform `T` operations with it. Generally, this helps catch one of the most common issues with null: assuming that something isn’t null when it actually is. Then, when you use that value, you are required to explicitly handle the case when the value is null.

The `match` expression is a control flow construct that does just this when used with enums: It will run different code depending on which variant of the enum it has, and that code can use the data inside the matching value.

## match

this allows you to compare a value against a series of patterns and then execute code based on which pattern matches. Patterns can be made up of literal values, variable names, wildcards, and many other things;

The power of `match` comes from the expressiveness of the patterns and the fact that the compiler confirms that all possible cases are handled.

```
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("Lucky penny!");
            1
        }
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}

fn main() {}
```

Comparing `match` to `if`, With `if`, the condition needs to evaluate to a Boolean value, but here it can be any type.

Next are the `match` arms. An arm has two parts: a pattern and some code. here it has a pattern that is the value `Coin::Penny` and then the `=>` operator that separates the pattern and the code to run (expression) .

---

When a `Coin::Quarter` matches, the `state` variable will bind to the value of that quarter’s state :

```
#[derive(Debug)]
enum UsState {
    Alabama,
    Alaska,
    // --snip--
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter(state) => {
            println!("State quarter from {state:?}!");
            25
        }
    }
}

fn main() {
    value_in_cents(Coin::Quarter(UsState::Alaska));
}
```

---

Since `match` is a catch all we have to specify any possible value, sometimes its not possible so we use `other` to catch any other value to a default thing :

```
fn main() {
    let dice_roll = 9;
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        other => move_player(other),
    }

    fn add_fancy_hat() {}
    fn remove_fancy_hat() {}
    fn move_player(num_spaces: u8) {}
}
```

Rust also has a pattern we can use when we want a catch-all but don’t want to _use_ the value in the catch-all pattern: `_` is a special pattern that matches any value and does not bind to that value. This tells Rust we aren’t going to use the value, so Rust won’t warn us about an unused variable.

```
fn main() {
    let dice_roll = 9;
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        _ => reroll(),
    }

    fn add_fancy_hat() {}
    fn remove_fancy_hat() {}
    fn reroll() {}
}
```

This example also meets the exhaustiveness requirement because we’re explicitly ignoring all other values in the last arm; we haven’t forgotten anything.

if we want nothing else happens when a value i not 3 or 7 :

```
fn main() {
    let dice_roll = 9;
    match dice_roll {
        3 => add_fancy_hat(),
        7 => remove_fancy_hat(),
        _ => (),
    }

    fn add_fancy_hat() {}
    fn remove_fancy_hat() {}
}
```

## if let and let else

it is more simple to use `if let` then match cases if we are waiting for one value for example :

```
fn main() {
    let config_max = Some(3u8);
    match config_max {
        Some(max) => println!("The maximum is configured to be {max}"),
        _ => (),
    }
}

// 

fn main() {
    let config_max = Some(3u8);
    if let Some(max) = config_max {
        println!("The maximum is configured to be {max}");
    }
}
```

Using `if let` means less typing, less indentation, and less boilerplate code. However, you lose the exhaustive checking `match` enforces that ensures that you aren’t forgetting to handle any cases.

(recall previous example of match) we could have done this :

```
#[derive(Debug)]
enum UsState {
    Alabama,
    Alaska,
    // --snip--
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

fn main() {
    let coin = Coin::Penny;
    let mut count = 0;
    if let Coin::Quarter(state) = coin {
        println!("State quarter from {state:?}!");
    } else {
        count += 1;
    }
}
```

---

introducing a method and `else ... let` for `ustate` :

```
#[derive(Debug)] // so we can inspect the state in a minute
enum UsState {
    Alabama,
    Alaska,
    // --snip--
}

impl UsState {
    fn existed_in(&self, year: u16) -> bool {
        match self {
            UsState::Alabama => year >= 1819,
            UsState::Alaska => year >= 1959,
            // -- snip --
        }
    }
}

enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter(UsState),
}

// not that good
fn describe_state_quarter(coin: Coin) -> Option<String> {
    if let Coin::Quarter(state) = coin {
        if state.existed_in(1900) {
            Some(format!("{state:?} is pretty old, for America!"))
        } else {
            Some(format!("{state:?} is relatively new."))
        }
    } else {
        None
    }
}

// not that good
fn describe_state_quarter(coin: Coin) -> Option<String> {
    let state = if let Coin::Quarter(state) = coin {
        state
    } else {
        return None;
    };

    if state.existed_in(1900) {
        Some(format!("{state:?} is pretty old, for America!"))
    } else {
        Some(format!("{state:?} is relatively new."))
    }
}

// best way usage of let ... else
fn describe_state_quarter(coin: Coin) -> Option<String> {
    let Coin::Quarter(state) = coin else {
        return None;
    };

    if state.existed_in(1900) {
        Some(format!("{state:?} is pretty old, for America!"))
    } else {
        Some(format!("{state:?} is relatively new."))
    }
}

fn main() {
    if let Some(desc) = describe_state_quarter(Coin::Quarter(UsState::Alaska)) {
        println!("{desc}");
    }
}
```
