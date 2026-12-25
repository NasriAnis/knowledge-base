String are used to store text and characters, unlike other programing language c doesn't have a string type instead we use the `char` type and create an array of characters.
```
char greetings[] = "Hello World!";  
printf("%s", greetings);
```

Since its an array you can choose to print a single character `%c`.

Beside we can modify characters in strings using indexes or even loop through the array.

```
char carName[] = "Volvo";  
int i;  
  
for (i = 0; i < 5; ++i) {  
  printf("%c\n", carName[i]);  
}
```

## Another Way Of Creating Strings

In the examples above, we used a "string literal" to create a string variable. This is the easiest way to create a string in C.

You should also note that you can create a string with a set of characters. This example will produce the same result as the example in the beginning of this page:

### Example
```
char greetings[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};  
printf("%s", greetings);
```

**Why do we include the `\0` character at the end?** This is known as the "null terminating character", and must be included when creating strings using this method. It tells C that this is the end of the string.

## Escape sequences

| Escape sequence | Meaning                                  |
| --------------- | ---------------------------------------- |
| \\              | \ character                              |
| \'              | ' character                              |
| \"              | " character                              |
| \?              | ? character                              |
| \a              | Alert or bell                            |
| \b              | Backspace                                |
| \f              | Form feed                                |
| \n              | Newline                                  |
| \r              | Carriage return                          |
| \t              | Horizontal tab                           |
| \v              | Vertical tab                             |
| \ooo            | Octal number of one to three digits      |
| \xhh . . .      | Hexadecimal number of one or more digits |

## String functions

C has many string functions which used to perform various operations on strings to use them we must include `<string.h>`.
### String length
To get the length of a string the `strlen()` is used.
```
char alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";  
printf("%zu", strlen(alphabet));
```
### Concatenate strings
To concatenate (combine) two strings we use the `strcat()` function.
```
char str1[20] = "Hello ";  
char str2[] = "World!";  
  
// Concatenate str2 to str1 (result is stored in str1)  
strcat(str1, str2);  
  
// Print str1  
printf("%s", str1);
```
### Copy strings
we use the `strcpy()`.
```
char str1[20] = "Hello World!";  
char str2[20];  
  
// Copy str1 to str2  
strcpy(str2, str1);  
  
// Print str2  
printf("%s", str2);
```
### Compare strings
we use the `strcmp()`, it returns 0 if the two strings are equal otherwise the value is not 0.
```
char str1[] = "Hello";  
char str2[] = "Hello";  
char str3[] = "Hi";  
  
// Compare str1 and str2, and print the result  
printf("%d\n", strcmp(str1, str2));  // Returns 0 (the strings are equal)  
  
// Compare str1 and str3, and print the result  
printf("%d\n", strcmp(str1, str3));  // Returns a negative value (the strings are not equal)
```
