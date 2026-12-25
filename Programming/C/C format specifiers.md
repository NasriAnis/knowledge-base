| Format Specifier | Type / Meaning                                | Example Usage              |
| ---------------- | --------------------------------------------- | -------------------------- |
| `%d`             | Signed decimal integer (`int`)                | `printf("%d", -10);`       |
| `%i`             | Signed integer (same as `%d`)                 | `printf("%i", x);`         |
| `%u`             | Unsigned integer (`unsigned int`)             | `printf("%u", 20u);`       |
| `%ld`            | Long integer (`long`)                         | `printf("%ld", l);`        |
| `%lu`            | Unsigned long                                 | `printf("%lu", ul);`       |
| `%lld`           | Long long (`long long`)                       | `printf("%lld", ll);`      |
| `%llu`           | Unsigned long long                            | `printf("%llu", ull);`     |
| `%hd`            | Short integer (`short`)                       | `printf("%hd", s);`        |
| `%hu`            | Unsigned short                                | `printf("%hu", us);`       |
| `%f`             | Float or double (printed as decimal)          | `printf("%f", 3.14);`      |
| `%lf`            | Double (for `scanf`, not needed for `printf`) | `scanf("%lf", &d);`        |
| `%e`             | Scientific notation (lowercase e)             | `printf("%e", x);`         |
| `%E`             | Scientific notation (uppercase E)             | `printf("%E", x);`         |
| `%g`             | Automatically choose normal or scientific     | `printf("%g", x);`         |
| `%c`             | Single character                              | `printf("%c", 'A');`       |
| `%s`             | String (char array)                           | `printf("%s", str);`       |
| `%p`             | Pointer address                               | `printf("%p", ptr);`       |
| `%x`             | Hexadecimal (lowercase)                       | `printf("%x", 255); // ff` |
| `%X`             | Hexadecimal (uppercase)                       | `printf("%X", 255); // FF` |
| `%o`             | Octal                                         | `printf("%o", 8); // 10`   |
| `%%`             | Print % symbol                                | `printf("%%");`            |
## Special for scanf
|Format|Reads|
|---|---|
|`%d`|int|
|`%u`|unsigned int|
|`%f`|float|
|`%lf`|double|
|`%c`|char|
|`%s`|string (until space)|
|`%hd`|short|
|`%ld`|long|
|`%lld`|long long|
## Controling decimal precision
The general rule is: `%.Nf`
Where **N = number of digits after the decimal point**.

`%.Ng` chooses the best format and `%.Ne` for scientific notation

this method can be used also for strings.
## Controlling width + precision
You can also combine width and precision: `%W.Pf`
- `W` = minimum width
- `P` = number of decimals

## Using them

Format specifiers are used together with the `printf()` to tell the compiler what type of data the variable is storing.
#### int input
we use the format specifier "%d" inside the printf()
```
int myNum = 15;  
printf("%d", myNum);  // Outputs 15
```
#### char input
we use the format specifier "%c"
#### float input
we use the format specifier "%f"
### Writing ways
```
int myNum = 15;  
printf("My favorite number is: %d", myNum);
```

```
int myNum = 15;  
char myLetter = 'D';  
printf("My number is %d and my letter is %c", myNum, myLetter);
```

Printing value without a variable :
```
printf("My favorite number is: %d", 15);  
printf("My favorite letter is: %c", 'D');
```

**Note**: "sizeof" returns "size_t". The type of unsigned integer of "size_t" can vary depending on platform. And, it may not be long unsigned int everywhere. In such cases, we use "%zu" for the format string instead of "%d".
