A reference is like a pointer, we use the `&` operator to create a reference that doesn't own the original one :

```
fn main() {
    let s1 = String::from("hello");

    let len = calculate_length(&s1); // pass a reference

    println!("The length of '{s1}' is {len}."); // can be used there
}

fn calculate_length(s: &String) -> usize { // function signature takes a reference
    s.len()
} // Here, s goes out of scope. But because s does not have ownership of what
  // it refers to, the String is not dropped.
```

A diagram of `&String` `s` pointing at `String` `s1` :

![](../../Files/Attachments/Pasted%20image%2020260430082424.png)

We call the action of creating a reference _borrowing_ in addition Just as variables are immutable by default, so are references. We’re not allowed to modify something we have a reference to. (unless we use mutable references)

## Example

the `&` indicates that this argument is a _reference_, which gives you a way to let multiple parts of your code access one piece of data without needing to copy that data into memory multiple times.

```
io::stdin()
	.read_line(&mut guess)
```

references are immutable by default. Hence, you need to write `&mut guess` rather than `&guess` to make it mutable.

## Mutable references

```
fn main() {
    let mut s = String::from("hello");

    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

this way we the `change` function can mutate the data pointed by the reference.

Mutable references have one big restriction: If you have a mutable reference to a value, you can have no other references to that value as we can see there : 
```
let mut s = String::from("hello");

let r1 = &mut s;
let r2 = &mut s;

// or

let r1 = &s; // no problem 
let r2 = &s; // no problem 
let r3 = &mut s; // BIG PROBLEM

println!("{r1}, {r2}");
```

we can use curly brackets to create a new scope, allowing for multiple mutable references, just not _simultaneous_ ones.

```
let mut s = String::from("hello");

{
	let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no problems.

let r2 = &mut s;
```

Users of an immutable reference don’t expect the value to suddenly change out from under them. However, multiple immutable references are allowed because no one who is just reading the data has the ability to affect anyone else’s reading of the data. (this makes the code mitigate data races bug only one reference can modify something).

Note that a reference’s scope starts from where it is introduced and continues through the last time that reference is used. So after the last usage of a `reference` a mutable `reference` can be declared and later used.

## Dangling references

Note : A **dangling pointer** is a pointer that still holds the address of memory that is no longer valid — meaning the memory it points to has been freed, deallocated, or gone out of scope, but the pointer itself wasn't set to `NULL` afterward. or in rust a pointer that references a location in memory that may have been given to someone else.

The compiler does check for that in rust :

```
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String { // dangle returns a reference to a String

    let s = String::from("hello"); // s is a new String

    &s // we return a reference to the String, s
} // Here, s goes out of scope and is dropped, so its memory goes away.
  // Danger!
```

to solve this we return the value itself :

```
fn no_dangle() -> String {
    let s = String::from("hello");

    s
}
```
