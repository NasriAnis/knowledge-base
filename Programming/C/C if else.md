Using familiar comparison conditions we can perform different actions for different decisions using conditional statements :
- Use `if` to specify a block of code to be executed, if a specified condition is `true`
- Use `else` to specify a block of code to be executed, if the same condition is `false`
- Use `else if` to specify a new condition to test, if the first condition is `false`
- Use `switch` to specify many alternative blocks of code to be executed

## if

Use the `if` statement to specify a block of code to be executed if a condition is `true`.

```
if (condition) {  
  // block of code to be executed if the condition is true  
}
```

## else

Use the `else` statement to specify a block of code to be executed if the condition is `false`.

```
if (condition) {  
  // block of code to be executed if the condition is true  
} else {  
  // block of code to be executed if the condition is false  
}
```

## else if

Use the `else if` statement to specify a new condition if the first condition is `false`.

```
if (condition1) {  
  // block of code to be executed if condition1 is true  
} else if (condition2) {  
  // block of code to be executed if the condition1 is false and condition2 is true  
} else {  
  // block of code to be executed if the condition1 is false and condition2 is false  
}
```

## Logical operators

You can combine or reverse conditions using logical operators. These work together with `if`, `else`, and `else if` to build more complex decisions.

- `&&` (AND) - all conditions must be true
- `||` (OR) - at least one condition must be true
- `!` (NOT) - reverses a condition (`true` → `false`, `false` → `true`)

## Ternary operator

The ternary operator (?:) in C is a type of conditional operator. The term "ternary" implies that the operator has three operands. The ternary operator is often used to put multiple conditional (if-else) statements in a more compact manner.

```
exp1 ? exp2 : exp3
```

- **exp1** − A Boolean expression evaluating to true or false
- **exp2** − Returned by the ? operator when exp1 is true
- **exp3** − Returned by the ? operator when exp1 is false

Example :
```
(a % 2 == 0) ? printf("%d is Even \n", a) : printf("%d is Odd \n", a);
/////////////////////////////////////////////////
c = (a >= b) ? a : b;
/////////////////////////////////////////////////
c = (a >= b) ? (printf("a is larger "), a) : (printf("b is larger "), b); // several expressions: separate them with commas, inside parentheses
```
### Nested ternary operator
```
exp1 ? (exp2 ? expr3 : expr4) : (exp5 ? expr6: expr7)
```
