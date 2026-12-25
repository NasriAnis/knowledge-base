Rust’s standard library includes a number of very useful data structures called _collections_.

Most other data types represent one specific value, but collections can contain multiple values. 

Unlike the built-in array and tuple types, the data that these collections point to is stored on the heap, which means the amount of data does not need to be known at compile time and can grow or shrink as the program runs.

- A _vector_ allows you to store a variable number of values next to each other.
- A _string_ is a collection of characters. We’ve mentioned the `String` type previously, but in this chapter, we’ll talk about it in depth.
- A _hash map_ allows you to associate a value with a specific key. It’s a particular implementation of the more general data structure called a _map_.

https://doc.rust-lang.org/std/collections/index.html

## Vectors

Vector : `Vec<t>` allows to store more than one value in a single data structure that puts all the values next to each other in memory. Vectors can only store values of the same type.

### Creating a new vector

```
let v: Vec<i32> = Vec::new(); // the type is specified since is not populated

let v = vec![1, 2, 3]; // macro, which will create a new vector 
					   // that holds the values you give it
```

### Updating a vector

```
let mut v = Vec::new();

v.push(5);
v.push(6);
v.push(7);
v.push(8);
```

### Reading elements of vectors

The two ways :
- indexing
- `get` method

```
let v = vec![1, 2, 3, 4, 5];

let third: &i32 = &v[2];
println!("The third element is {third}");


// When we use the `get` method with the index passed as an argument, we get an `Option<&T>` that we can use with `match`.

let third: Option<&i32> = v.get(2);
match third {
	Some(third) => println!("The third element is {third}"),
	None => println!("There is no third element."),
}
```

this wont work :

```
let mut v = vec![1, 2, 3, 4, 5];

let first = &v[0];

v.push(6);

println!("The first element is: {first}");
```

 Why should a reference to the first element care about changes at the end of the vector? This error is due to the way vectors work: Because vectors put the values next to each other in memory, adding a new element onto the end of the vector might require allocating new memory and copying the old elements to the new space, if there isn’t enough room to put all the elements next to each other where the vector is currently stored. In that case, the reference to the first element would be pointing to deallocated memory. The borrowing rules prevent programs from ending up in that situation.

https://doc.rust-lang.org/nomicon/vec/vec.html

### Iterating over a vector

```
let v = vec![100, 32, 57];
for i in &v {
	println!("{i}");
}
```

We can also iterate over mutable references to each element in a mutable vector in order to make changes to all the elements.

```
let mut v = vec![100, 32, 57];
for i in &mut v {
	*i += 50;
}
```

### Using enums to store multiple types

We can define an enum whose variants will hold the different value types, and all the enum variants will be considered the same type: that of the enum. Then, we can create a vector to hold that enum and so, ultimately, hold different types.

```
enum SpreadsheetCell {
	Int(i32),
	Float(f64),
	Text(String),
}

let row = vec![
	SpreadsheetCell::Int(3),
	SpreadsheetCell::Text(String::from("blue")),
	SpreadsheetCell::Float(10.12),
];
```

### APIs

https://doc.rust-lang.org/std/vec/struct.Vec.html

## Strings

Similar to a `Vec<T>` Strings can grow in size and many other things.

```
let mut s1 = String::from("foo");
let s2 = "bar";
s1.push_str(s2);
println!("s2 is {s2}");
```

```
let mut s = String::from("lo");
s.push('l');
```

```
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // note s1 has been moved here and can no longer be used
```

The reason `s1` is no longer valid after the addition, and the reason we used a reference to `s2`, has to do with the signature of the method that’s called when we use the `+` operator. The `+` operator uses the `add` method, whose signature looks something like this: `fn add(self, s: &str) -> String {`

### Indexing

Rust strings don’t support indexing. but why ? A `String` is a wrapper over a `Vec<u8>`, when stored not all language encode 1 letter to 1 byte so to prevent bugs rust doesn't support `String` indexing.

### Bytes, Scalar Values, and Grapheme Clusters

https://doc.rust-lang.org/book/ch08-02-strings.html#bytes-scalar-values-and-grapheme-clusters

### Slicing Strings

Indexing into a string is often a bad idea because it’s not clear what the return type of the string-indexing operation should be: a byte value, a character, a grapheme cluster, or a string slice. If you really need to use indices to create string slices, therefore, Rust asks you to be more specific.

Rather than indexing using `[]` with a single number, you can use `[]` with a range to create a string slice containing particular bytes:

`let hello = "Здравствуйте";  let s = &hello[0..4];`

Here, `s` will be a `&str` that contains the first 4 bytes of the string. Earlier, we mentioned that each of these characters was 2 bytes, which means `s` will be `Зд`.

If we were to try to slice only part of a character’s bytes with something like `&hello[0..1]`, Rust would panic at runtime in the same way as if an invalid index were accessed in a vector.

### iterating over Strings

```
for c in "Зд".chars() {
    println!("{c}");
}

-----------------------------

for b in "Зд".bytes() {
    println!("{b}");
}
```

## Hash maps

 The type `HashMap<K, V>` stores a mapping of keys of type `K` to values of type `V` using a _hashing function_, which determines how it places these keys and values into memory.

### Hash map creation

```
use std::collections::HashMap;

let mut scores = HashMap::new(); // new empty hash map

scores.insert(String::from("Blue"), 10); // inserting a key and value
scores.insert(String::from("Yellow"), 50);
```

Just like vectors, hash maps store their data on the heap. This `HashMap` has keys of type `String` and values of type `i32`. Like vectors, hash maps are homogeneous: All of the keys must have the same type, and all of the values must have the same type.

### Accessing values 

We can get a value out of the hash map by providing its key to the `get` method

```
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

let team_name = String::from("Blue");
let score = scores.get(&team_name).copied().unwrap_or(0);
```

The `get` method returns an `Option<&V>`; if there’s no value for that key in the hash map, `get` will return `None`. This program handles the `Option` by calling `copied` to get an `Option<i32>` rather than an `Option<&i32>`, then `unwrap_or` to set `score` to zero if `scores` doesn’t have an entry for the key.

we can iterate through the value :

```
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);

for (key, value) in &scores {
	println!("{key}: {value}");
}
```

### Ownership in hash maps

For types that implement the `Copy` trait, like `i32`, the values are copied into the hash map. for owned values like String ownership is taken. If we insert references to values into the hash map, the values won’t be moved into the hash map. The values that the references point to must be valid for at least as long as the hash map is valid.

### Updating a hash map

Overwriting a value : If we insert a key and a value into a hash map and then insert that same key with a different value, the value associated with that key will be replaced.

Adding a Key and Value Only If a Key Isn’t Present : 
```
use std::collections::HashMap;

let mut scores = HashMap::new();
scores.insert(String::from("Blue"), 10);

scores.entry(String::from("Yellow")).or_insert(50);
scores.entry(String::from("Blue")).or_insert(50);

println!("{scores:?}");
```

Updating a value based on the old one : 
```
use std::collections::HashMap;

let text = "hello world wonderful world";

let mut map = HashMap::new();

for word in text.split_whitespace() {
	let count = map.entry(word).or_insert(0);
	*count += 1;
}

println!("{map:?}");
```

This code will print `{"world": 2, "hello": 1, "wonderful": 1}` (the order can change).
