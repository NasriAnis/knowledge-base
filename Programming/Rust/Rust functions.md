functions are declared using the `fn` keyword.

## Parameters

```
fn main() {
    print_labeled_measurement(5, 'h');
}

fn print_labeled_measurement(value: i32, unit_label: char) {
    println!("The measurement is: {value}{unit_label}");
}
```

## Statements and expressions

The difference between a statement and an expression is that, a statement is an instruction that perform some action but doesn't return something. where as expressions evaluate to a resultant value.

this are statements :
```
let y = 6;
------------------------
fn main() { 
	let y = 6; 
} // functions definitions are also statements.
```

these are expressions :
```
4 + 3 //math operations
```

Expressions can be part of a statement : `let x = 6;` there 6 is an expression that evaluate to the value 6. Calling a function is an expression. Calling a macro is an expression.

A new scope block created with curly brackets is an expression, for example:
```
fn main() { 
	let y = { // the block is an expression
		let x = 3; 
		x + 1 
	}; 
	
	println!("The value of y is: {y}"); 
}
```

### Note :
Note the `x + 1` line without a semicolon at the end. Expressions do not include ending semicolons. If you add a semicolon to the end of an expression, you turn it into a statement, and it will then not return a value.

## Return values

In rust functions can return a value, this is declared using the `->` operator (note that return values doesn't have a name.)

```
fn five() -> i32 { // return type specified
	5 // expression (no semi colone) as seen previously
} 

fn main() { 
	let x = five(); 
	println!("The value of x is: {x}"); 
}
```

the return value of a function is synonymous with the value of the final expression. we can also use the `return` to return from a function (earlier) and specify a value.

another example :

```
fn main() {
    let x = plus_one(5);

    println!("The value of x is: {x}");
}

fn plus_one(x: i32) -> i32 {
    x + 1
}
```

we can also return multiple values using tuples :

```
fn main() {
    let s1 = String::from("hello");

    let (s2, len) = calculate_length(s1);

    println!("The length of '{s2}' is {len}.");
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len(); // len() returns the length of a String

    (s, length)
}
```
