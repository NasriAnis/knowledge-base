To define a variable in rust we use the `let` command. By default variables are immutable until we specify the `mut` keyword.

```
let x = 5; // cant be modified until certain conditions are met
let mut x = 5; // can be modifiyed
```

The point of mutability is that it is easier to maintains and easier for future readers.

the value of an immutable variable is known at runtime and lives at memory.

## Constants

Constant are value that are bounded to a name. Constant are declared using the `const` keyword and the type of the value must be annotated.

```
const THREE_HOURS_IN_SECS: u32 = 60 * 60 * 3;
```

A constant is more like an alias for a value the name only exists in source code. By the time the program runs, the name is gone and the value is just baked in directly wherever you used it.

The value of a constant is known at compile time.

## Shadowing

In rust we can declare a variable with the name of another variable (this is called shadowing).

to shadow a variable we use the same variable name as well as the `let` keyword :

```
let x = 5; // imutable
let x = x + 2; // changed the imutable variable
```

if we shadow a variable inside a scope and the scope closes the variable retake its previous value :

```
let x = 3;

{
	let x = x * 2; // there x == 6
}

// there x == 3
```

### Difference between shadowing and making a variable mutable :

First when using mutable variable the variable content can be modified whiteout us knowing, however when shadowing we are sure that we did it since we used the `let` keyword.

Second when we shadow a variable we create a complete new one this way we can change the variable type easily contrary to mutable variables.
