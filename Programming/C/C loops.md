Loops can execute a block of code as long as a specified condition is true.

Loops are handy because they save time, reduce errors, and they make code more readable.

## for

When you know exactly how many times you want to loop through a block of code, use the `for` loop instead of a `while` loop:

### Syntax
```
for (expression 1; expression 2; expression 3) {  
  // code block to be executed
}
```

**Expression 1** is executed (one time) before the execution of the code block.

**Expression 2** defines the condition for executing the code block.

**Expression 3** is executed (every time) after the code block has been executed.

```
int i;  
  
for (i = 0; i < 5; i++) {  
  printf("%d\n", i);  
}
```

## Nested for

it is also possible to place a loop inside another loop and it is called a nested for loop

```
int i, j;  
  
// Outer loop  
for (i = 1; i <= 2; ++i) {  
  printf("Outer: %d\n", i);  // Executes 2 times  
  
  // Inner loop  
  for (j = 1; j <= 3; ++j) {  
    printf(" Inner: %d\n", j);  // Executes 6 times (2 * 3)  
  }  
}
```

## while

The `while` loop repeats a block of code as long as a specified condition is `true`:
### Syntax
```
while (condition) {  
  // code block to be executed  
}
```

## do while

The `do/while` loop is a variant of the `while` loop. This loop will execute the code block once, before checking if the condition is true, then it will repeat the loop as long as the condition is true.

### Syntax
```
do {  
  // code block to be executed}  
while (condition)
```
