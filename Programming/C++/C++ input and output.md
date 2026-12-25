## Library header files
| Sr.No | Header File & Function and Description                                                                                                                                                                                                                                                                                                                             |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1     | `<iostream>`<br><br>This file defines the **cin, cout, cerr** and **clog** objects, which correspond to the standard input stream, the standard output stream, the un-buffered standard error stream and the buffered standard error stream, respectively.                                                                                                         |
| 2     | `<iomanip>`<br><br>This file declares services useful for performing formatted I/O with so-called parameterized stream manipulators, such as **setw** and **setprecision**.                                                                                                                                                                                        |
| 3     | `<fstream>`<br><br>This file declares services for user-controlled file processing. We will discuss about it in detail in File and Stream related chapter.                                                                                                                                                                                                         |
| 4     | <bits/stdc++.h><br><br>This header file includes most of the standard C++ libraries, which adds a wide range of functionalities without the need to specify each library individually. This is particularly helpful during coding contests. it includes : `#include` `<iostream>`<br> `#include` `<string>`<br> `#include` `<vector>`<br> `#include` `<algorithm>` |

#### Output stream
`cout <<`
#### Input stream
`cin >>`
#### Error stream
`cerr <<` used to report errors, non buffered.
#### Log stream
`clog <<` used for logging and non urgent diagnostics

## cin

Below is a table of most commonly used functions of C++ cin object :

| Functions         | Definition                                                                                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **cin.get()**     | The cin.get() function **reads a single character** including whitespace from input stream.                                                                            |
| **cin.getline()** | It **reads a line of text** from user input **along with whitespaces** until it reaches end of the line or newline character. `cin.getline(variable, number be read);` |
| **cin.read()**    | You can specify the number of characters you want to read from input stream using cin.read() function.                                                                 |
| **cin.putback()** | The cin.putback() function puts a character back into the input stream that was removed after using get() function to read the character.                              |
| **cin.peek()**    | It looks at the next character in the input stream without removing it unlike **get() function** that removes the character.                                           |
| **cin.good()**    | It checks the state of input stream and **returns true** if the input stream is in a **good state** with no errors.                                                    |
| **cin.bad()**     | It checks the state of input stream and **returns true** if an **error occurs** in the stream that can not be recovered.                                               |
| **cin.fail()**    | It returns true for **failed operations** on the input stream.                                                                                                         |
| **cin.clear()**   | It **clears the error flags** of the stream and reset it to good state.                                                                                                |
| **cin.ignore()**  | The cin.ignore() function is used to **skip and discard** characters from the input buffer so they are not read by the next input operation.                           |
| **cin.gcount()**  | It **returns the count** of characters extracted by the last unformatted input operation including whitespaces.                                                        |
| **cin.seekg()**   | It is used in **file handling** to **set the position** of the get pointer in the input stream. It is generally used with file streams **(ifstream)**.                 |
| **cin.eof()**     | It returns true upon reaching end of file in the input stream.                                                                                                         |
| **cin.rdbuf()**   | It returns the stream buffer object of cin that can be used to read from or redirect the input stream directly.                                                        |
to see examples visit : https://www.tutorialspoint.com/cplusplus/cpp_cin.htm

## cout

Below is a table of most commonly used functions of C++ cout object :

| Functions            | Definition                                                                                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **cout.put()**       | The cout.put() function **writes a single character** to the output stream.                                                                     |
| **cout.write()**     | It **writes a specified number of characters** from a character array or string to the output stream. `cout.write(text, 7);`                    |
| **cout.flush()**     | The flush() function displays all pending output by **forcing the output buffer to empty** immediately.                                         |
| **cout.good()**      | It checks the state of output stream and **returns true** if the output stream is in a **good state** with no errors.                           |
| **cout.bad()**       | It checks the state of output stream and **returns true** if an **error occurs** in the stream that can not be recovered.                       |
| **cout.fail()**      | It returns true for both recoverable and non-recoverable errors in the output stream.                                                           |
| **cout.clear()**     | It **clears the error flags** of the stream and reset it to good state. The clear() function is also used to set error states of output stream. |
| **cout.width()**     | The cout.width() function is used to **set the minimum field width** for the next output operation.                                             |
| **cout.precision()** | It **sets the precision** for floating-point numbers displayed in the output stream.                                                            |
| **cout.fill()**      | It **sets the fill character** that is used to pad output when the width is greater than the number of characters to be displayed.              |
| **cout.seekp()**     | It is used to **set the position** of the put pointer in the output stream. It is generally used with file streams **(ofstream)**.              |
| **cout.tellp()**     | It returns the current position of the put pointer in the output stream. It is generally used with file streams **(ofstream)**.                 |
| **cout.eof()**       | It returns true upon reaching end of file in the output stream.                                                                                 |
| **cout.rdbuf()**     | It returns the stream buffer object of cout that can be used to write to or redirect the output stream directly.                                |
for examples visit : https://www.tutorialspoint.com/cplusplus/cpp_cout.htm

## Manipulators

https://www.tutorialspoint.com/cplusplus/cpp_manipulators.htm
Manipulators in C++ are **special functions or objects** that are used with insertion **(<<)** and extraction **(>>)** operators **(cin/cout)** to control the input and output streams. You can change the format to display the output or how to read an input. The manipulators are declared in `<iostream>` and `<iomanip>` headers.
### Output stream manipulation

| Manipulators    | Definition                                                   | Syntax                                 |
| --------------- | ------------------------------------------------------------ | -------------------------------------- |
| **endl**        | It inserts a **newline** and **flushes** the output buffer.  | cout << "Tutorials" << endl;           |
| **setw(n)**     | It **sets the field width** for the next output operation.   | cout << setw(5) << 57;                 |
| **setfill()**   | It sets the **fill character**.                              | cout << setfill('*') << setw(5) << 42; |
| **showpoint**   | It displays **decimal point** for floating point numbers.    | cout << showpoint << 7.0;              |
| **noshowpoint** | It hides the decimal point.                                  | cout << noshowpoint << 7.0;            |
| **showpos**     | It is used for displaying **'+'** sign for positive numbers. | cout << showpos << 57;                 |
| **noshowpos**   | It hides **'+'** sign for positive numbers.                  | cout << noshowpos << 57;               |
| **flush**       | It **flushes** the output stream without newline.            | cout << "Data" << flush;               |
| **ends**        | It is used for inserting a null character and then flushes.  | cout << "String" << ends;              |
### Input stream manipulation
|Manipulators|Definition|Syntax|
|---|---|---|
|**ws**|It removes the whitespace character.|cin >> ws >> str;|
|**noskipws**|It avoids skipping whitespaces.|cin >> noskipws >> ch;|
### Alignment manipulators
| Manipulators | Definition                                               | Syntax                              |
| ------------ | -------------------------------------------------------- | ----------------------------------- |
| **left**     | It **left aligns** the output within field width.        | cout << left << setw(10) << "Hi";   |
| **right**    | It **right aligns** the output within field width.       | cout << right << setw(10) << "Hi";  |
| **internal** | It is used to **insert padding** between sign and value. | cout << internal << setw(6) << -57; |
### Floating point manipulators
| Manipulators        | Definition                                                                                               | Syntax                                 |
| ------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **setprecision(n)** | It sets the precision for decimal output. It specifies upto how many decimal points, we want the output. | cout << setprecision(2) << 1.41421356; |
| **fixed**           | It represents the given number in fixed-point notation.                                                  | cout << fixed << 1.41421356;           |
| **scientific**      | It represents the given number in scientific notation.                                                   | cout << scientific << 1234.5;          |
### Numeric base and case manipulators
|Manipulators|Definition|Syntax|
|---|---|---|
|**dec**|It sets the given value as **decimal output**.|cout << dec << 57;|
|**oct**|It sets the given value as **octal output**.|cout << oct << 57;|
|**hex**|It sets the given value as **hexadecimal output**.|cout << hex << 57;|
|**setbase**|It is used for setting the numeric base as decimal, octal, or hexadecimal in the output.|cout << setbase(16) << 42;|
|**showbase**|It is used to **display** the **base prefix** in the output.|cout << showbase << hex << 42;|
|**noshowbase**|It **hides base prefix** in the output.|cout << noshowbase << hex << 42;|
|**uppercase**|It represents hex and scientific in **uppercase** letters.|cout << uppercase << hex << 255;|
|**nouppercase**|It represents hex and scientific in **lowercase** letters.|cout << nouppercase << hex << 255;|
### Boolean manipulators

| Manipulators    | Definition                          | Syntax                       |
| --------------- | ----------------------------------- | ---------------------------- |
| **boolalpha**   | It displays booleans as true/false. | cout << boolalpha << true;   |
| **noboolalpha** | It displays booleans as 1/0.        | cout << noboolalpha << true; |
### Time and date manipulators
| Manipulators | Definition                                                    | Syntax                             |
| ------------ | ------------------------------------------------------------- | ---------------------------------- |
| **put_time** | It is used to format and output time in the specified format. | cout << put_time(&tm, "%Y-%m-%d"); |
| **get_time** | It is used for parsing the formatted time input.              | cin >> get_time(&tm, "%Y-%m-%d");  |
