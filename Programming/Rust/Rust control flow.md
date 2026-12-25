## if

basic syntax :

```
fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }
}
```

### Using if in let statement

basic Syntax : 

```
fn main() {
    let condition = true;
    let number = if condition { 5 } else { 6 };

    println!("The value of number is: {number}");
}
```

## loop

the `loop` keyword tells rust to execute a block of code an infinite amount of time. until we tell it to using the `break` keyword. We can also use the `continue` keyword to skip an iteration.

basic syntax :
```
fn main() {
    loop {
        println!("again!");
    }
}
```

### Returning value from a loop
We can add the value we wanna return after the `break` statement :

```
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2; // we can laos use return to exit the whole function
        }
    }; // the semi colone end the let statement.

    println!("The result is {result}");
}
```

### Loop labels
When having nested loops the `break` and `continue` only work for the inner loop. We can specify a label for a loop that we can use for these keywords (this will make the effect on the specified loop label).

loops label begin with a single `'` :

```
fn main() {
    let mut count = 0;
    'counting_up: loop { // specified the labl
        println!("count = {count}");
        let mut remaining = 10;

        loop {
            println!("remaining = {remaining}");
            if remaining == 9 {
                break;
            }
            if count == 2 {
                break 'counting_up; // label usage
            }
            remaining -= 1;
        }

        count += 1;
    }
    println!("End count = {count}");
}
```

## while

basic syntax :

```
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{number}!");

        number -= 1;
    }

    println!("LIFTOFF!!!");
}
```

## for

basic syntax :

```
fn main() {
    let a = [10, 20, 30, 40, 50];

    for element in a {
        println!("the value is: {element}");
    }
}
```

we can also loop through ranges :

```
fn main() {
    for number in (1..4).rev() { // rev() for reverse range
        println!("{number}!");
    }
    println!("LIFTOFF!!!");
}
```

using the `Range` provided in the standard library.
