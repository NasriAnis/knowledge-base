## Hex encoded ASCII

challenge :
```python
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys


try:
    entered_password = open("bvtg", "rb").read()
except FileNotFoundError:
    print("Input file not found...")
    sys.exit(1)
correct_password = b"pemawbwp"

print(f"Read {len(entered_password)} bytes.")


entered_password = bytes.fromhex(entered_password.decode("l1"))


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

code response :
```python
#!/usr/bin/env python3

# The correct password in bytes
correct_password = b"pemawbwp"

# Convert to hex string (reverse of bytes.fromhex)
hex_password = correct_password.hex()

print(f"Correct password in bytes: {correct_password}")
print(f"Hex representation: {hex_password}")

# Encode as latin-1 (reverse of .decode("l1"))
password_latin1 = hex_password.encode('latin-1')

print(f"Password encoded in Latin-1: {password_latin1}")
print(f"As string: {hex_password}")

# Create the file content that should be in "bvtg"
print("\n" + "="*50)
print("To get the flag, create a file named 'bvtg' with this content:")
print("="*50)
print(hex_password)

# Save to file
with open("bvtg", "wb") as f:
    f.write(password_latin1)
```

explanation :
```python
# Step 1: Read the file "bvtg"
entered_password = open("bvtg", "rb").read()
# Example: if bvtg contains "70656d6177627770", 
# entered_password = b'70656d6177627770'

# Step 2: Decode using Latin-1
entered_password.decode("l1")
# b'70656d6177627770' → "70656d6177627770" (string)

# Step 3: Convert hex string to bytes
entered_password = bytes.fromhex("70656d6177627770")
# "70656d6177627770" → b'pemawbwp'

# Step 4: Compare
if entered_password == correct_password:  # b'pemawbwp' == b'pemawbwp' ✓
```

Working Backwards (Our Solution):
We know the **final result** must be `b"pemawbwp"`. Let's reverse each step:

Reverse Step 3: bytes → hex string
```python
correct_password = b"pemawbwp"
hex_password = correct_password.hex()
# b'pemawbwp' → "70656d6177627770"
```

**Why?** Each character converts to hex:
- `p` = 0x70
- `e` = 0x65
- `m` = 0x6d
- etc.

Reverse Step 2: Already a string, no change needed

```python
# We have: "70656d6177627770"
# Latin-1 decode expects bytes, so we keep this as a string for the file
```

Reverse Step 1: Write to file

```python
# The file "bvtg" must contain the string: "70656d6177627770"
with open("bvtg", "wb") as f:
    f.write(b"70656d6177627770")  # or hex_password.encode('latin-1')
```

Visual Comparison:

| **What We Put in File** | **After decode("l1")** | **After fromhex()** | **Comparison**                   |
| ----------------------- | ---------------------- | ------------------- | -------------------------------- |
| `70656d6177627770`      | `"70656d6177627770"`   | `b'pemawbwp'`       | `b'pemawbwp'` == `b'pemawbwp'` ✓ |

Simple Analogy:

Think of it like a locked box:
- **The lock** expects the key `b'pemawbwp'`
- **But the lock processes your input** by: reading → decoding latin-1 → converting from hex
- **So you can't give it** `pemawbwp` directly
- **You must give it** the hex version `70656d6177627770`, so after processing it becomes `pemawbwp`

That's why `70656d6177627770` is the exact code needed!
### Background
Now, let's talk about `str`ings! In Python, strings are meant for human consumption. A string is a sequence of characters that a human might write down, read, speak, and dream. This includes things like letters of the alphabet but also things like 🕴️. When one thinks about how many different letters of different alphabets and different emoji and so on there are, it's clear that there are _thousands_ of different options for each character of a string.

The representation of a human-readable character as a bunch of bytes in memory is yet another _Encoding_ (here, used as a noun). A character, such as 🐉, is "encoded" (here, used as a verb) by bytes in memory, and those bytes "decode" to that character. In this use of "encoding" and "decoding", the data actually stays the same, but its interpretation changes: the encoding is applied by, say, your commandline terminal to translate the bytes being sent by the program into the characters and emoji you see on the screen.

In Python, you convert a `str` to its equivalent `bytes` by doing `my_string.encode()`. If you have a bunch of bytes that you want to interpret as a string, you can do `my_bytes.decode()`. But how are string characters mapped to byte values?

Back in its early days (say, pre-2000), when computing was less international and people still typed `:-)` instead of 🙂, people didn't really worry about the limited number of characters that a single byte could represent. Thus, early encodings simply encoded each character to be a single byte, with a resulting limit of 256 possible characters. Because early computing was predominantly US- and Western Europe-based, the most popular such encoding, specifically designed to represent characters in the Latin alphabet with various byte values, was [_ASCII_](https://en.wikipedia.org/wiki/ASCII), dating back to 1963 (ancient history by computing standards!).

ASCII is pretty simple: every character is one byte, uppercase letters are `0x40+letter_index` (e.g., A is `0x41`, F is `0x46`, and Z is `0x5a`), lowercase letters are `0x60+letter_index` (a is `0x61`, f is `0x66`, and z is `0x7a`), and numbers (yes, the numeric characters you're seeing are _not_ bytes of those values, they are ASCII-encoded number characters) are `0x30+number`, so 0 is `0x30` and 7 is `0x37`. Useful special characters are sprinkled around the mapping as well: forward slash (`/` is `0x2f`), space is `0x20`, and newline is `0x0a`. Because early computing pioneers were making stuff up as they went along, some of the ASCII characters aren't really characters: `0x07` is a _bell_; it literally makes your terminal beep when it is "printed" out! Other "control characters" do other whacky things: `0x08`, for example, _deletes the last character_ on the terminal instead of being a character itself.

Byte values below `0x80` (`128`), considered "standard ASCII", were pretty universally defined even for non-English countries. You can see this whole standard ASCII definition with `man ascii`! You can also use standard ASCII in python to encode strings: `my_string.encode("ascii")`. But beware, standard ASCII doesn't define values above `0x80`, so if you _decode_ bytes that have those values, you will get an exception! This, for example, won't work: `b"\x80".decode("ascii")`.

Values _above_ `0x80` ("extended ASCII") were used by different countries for their own characters, leading to some chaos due to colliding byte values. In the US, the typical "extended ASCII" encoding was called [Latin 1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1), and it defined a character for each of the 256 possible byte values. This is useful for us because we can use "latin1" to easily convert between Python's bytes and strings, including: `b"\x80".decode("latin1")`.

In this challenge, we want you to give us ASCII-encoded hex values (fun fact: specifying byte values in hexadecimal is called "hex encoding"!), and we'll match them against the password. Good luck!

---

**NOTE:** As you read the challenge to understand what value you need to send, you'll notice that some parts of the `bytes` constant specified for `correct_password` looks ... weird. Each byte in `correct_password` represents a byte in memory, but they often still have useful, human-relevant information. Printing _every_ byte with escape sequences, though it would be valid, would not be as useful for humans, even if bytes aren't _really_ meant for human consumption. Thus, the Python developers decided to represent bytes as ... standard ASCII! Python `bytes` are specified using ASCII characters, with the weirder "non-printable" ones (e.g., anything over `0x80` and a few others are specified using `\x` _escape sequences_). This can work for normal characters as well: `\x41` happily encodes `A`. Some other special characters have their own bespoke escape sequences: for example, `\n` encodes a newline character (equivalent to `\x0a`). You can see other escape sequences in `man ascii`. Because `\` is used as an escape sequence, Python (and other languages that use the escape sequence concept, which is almost everything) must specify an _actual_ backslash as an escape sequence as well (specifically, `\\` encodes a `\` byte with a value of `0x5c`).

## Hex encoded UTF-8

challenge :
```
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys


print("Enter the password:")
entered_password = sys.stdin.buffer.read1()
correct_password = "📊 🚔 🔦 🕞".encode("utf-8")

print(f"Read {len(entered_password)} bytes.")


entered_password = bytes.fromhex(entered_password.decode("l1"))


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

response :
```
correctpasswd = "📊 🚔 🔦 🕞".encode("utf-8") # b'\xf0\x9f\x93\x8a \xf0\x9f\x9a\x94 \xf0\x9f\x94\xa6 \xf0\x9f\x95\x9e'

passwd = correctpasswd.hex()
passwd = passwd.encode("l1")

print(passwd)
```

### Background
Once computing went international and emojis were added, people needed to be able to use more than 256 possible characters at a time. In the modern era, this has been largely solved by the [UTF-8](https://en.wikipedia.org/wiki/UTF-8) encoding. UTF-8 is a specific multi-byte encoding of [Unicode](https://en.wikipedia.org/wiki/Unicode), a global standardized character set containing essentially all characters known to humanity, plus the fun emoji that you know and love. There are many ways to encode Unicode, and UTF-8 is one of them. Unicode (character set) is to UTF-8 (encoding) as English (character set) is to standard ASCII (encoding).

Conveniently, UTF-8 is backwards-compatible with standard ASCII (e.g., standard ASCII byte values represent the same character in UTF-8 as in ASCII), but in certain situations will use _more than one byte_ to represent a single character. This allows UTF-8 to have essentially limitless character options (it can always interpret more bytes!): currently, it supports well over 1,000,000 characters!

UTF-8 is (by default) how Python's strings are specified, so you can do stuff like `my_string = "💥"`). You can convert that into the actual byte representation (as it's stored in bytes in memory) by doing `my_string.encode("utf-8")` which, in the case of the emoji in question, results in the bytes `b'\xf0\x9f\x92\xa5'`. Those four bytes represent that emoji in UTF-8.

In this challenge, you will learn to craft emoji bytes. We want you to create raw bytes representing UTF-8 emoji, hex-encode them, and send those hex values to us.

## Nested encoding

challenge :
```python
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys


try:
    entered_password = open(sys.argv[1], "rb").read()
except FileNotFoundError:
    print("Input file not found...")
    sys.exit(1)
correct_password = b"yqwunhqr"

print(f"Read {len(entered_password)} bytes.")


entered_password = bytes.fromhex(entered_password.decode("l1"))
entered_password = bytes.fromhex(entered_password.decode("l1"))
entered_password = bytes.fromhex(entered_password.decode("l1"))
entered_password = bytes.fromhex(entered_password.decode("l1"))


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

Response script :
```python
# The correct password in bytes
password = b"yqwunhqr"
result = password 
 
for x in range(4):
     # Convert to hex string (reverse of bytes.fromhex)
       result = result.hex()                                                                       
     # Encode as latin-1 (reverse of .decode("l1"))
     result = result.encode('latin-1')

print(result)

```

## Base64

challenge :
```
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys

import base64


print("Enter the password:")
entered_password = sys.stdin.buffer.read1()
correct_password = b"\xf0\x06\xb4\x18\x17'i\xdd"

print(f"Read {len(entered_password)} bytes.")


entered_password = base64.b64decode(entered_password.decode("l1"))


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

response :
```
import base64
 
passwd = b"\xf0\x06\xb4\x18\x17'i\xdd"                                              
passwd_encoded = base64.b64encode(passwd)   

print(passwd_encoded.decode())  # Print as string to see the base64
```

## Obfuscation

challenge :
```
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys

import base64


def reverse_string(s):
    return s[::-1]


print("Enter the password:")
entered_password = sys.stdin.buffer.read1()
correct_password = b"\xd1\xa6; E_\xa6\x9d"

print(f"Read {len(entered_password)} bytes.")


entered_password = bytes.fromhex(entered_password.decode("l1"))
entered_password = entered_password[::-1]
entered_password = bytes.fromhex(entered_password.decode("l1"))
entered_password = entered_password[::-1]

correct_password = base64.b64encode(correct_password)
correct_password = correct_password[::-1]
correct_password = correct_password[::-1]
correct_password = base64.b64encode(correct_password)


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

response :
```
import base64

# 1. First, calculate the exact final target string we need to match
correct_password = b"\xd1\xa6; E_\xa6\x9d"
correct_password = base64.b64encode(correct_password)
correct_password = correct_password[::-1]
correct_password = correct_password[::-1]
final_target = base64.b64encode(correct_password)

# 2. Now, work backward to find the required input
# The challenge does:

# t1 = fromhex -> t2 = reverse -> t3 = fromhex -> t4 = reverse
t4 = final_target

# Reverse of [::-1] is just reversing it again
t3 = t4[::-1]

# The reverse of `bytes.fromhex(x.decode("l1"))` is `.hex().encode("l1")`
t2 = t3.hex().encode("l1")

# Reverse the first reversal
t1 = t2[::-1]

# Reverse the first fromhex
original_input = t1.hex().encode("l1")

print("The password you need to enter is:")
print(original_input.decode("l1"))
```

## UTF mixups

challenge :
```
#!/usr/bin/exec-suid -- /bin/python3 -I

import sys


print("Enter the password:")
entered_password = sys.stdin.buffer.read1()
correct_password = b"cohijjwo"

print(f"Read {len(entered_password)} bytes.")

assert entered_password != correct_password

entered_password = entered_password.decode("utf-16")
entered_password = entered_password.encode("latin1")


if entered_password == correct_password:
    print("Congrats! Here is your flag:")
    print(open("/flag").read().strip())
else:
    print("Incorrect!")
    sys.exit(1)
```

response :
```
passwd = b"cohijjwo"
passwdlat = passwd.decode("latin1")  # Get string from latin1
passs = passwdlat.encode("utf-16")   # Encode to UTF-16 bytes 
print(passs)  
```

then pipe the output to the challenge :
```
printf '\xff\xfec\x00o\x00h\x00i\x00j\x00j\x00w\x00o\x00' | /challenge/runme
```
### Background
UTF-8 is the current king of encodings. It is used, for example, by the [vast majority](https://en.wikipedia.org/wiki/Popularity_of_text_encodings) of websites on the internet.

But it's not the only game in town. Outside of the web, other encodings are present in significant numbers. For various (misguided) technical reasons, Windows systems often use a different Unicode encoding: UTF-16. This encoding represents the same Unicode characters _using different byte values_! Needless to say, this leads to much confusion, and occasionally, security vulnerabilities.

A common way encoding mixups lead to security vulnerabilities is by incorrectly decoding data to perform security checks, then correctly (and differently) decoding it later to actually carry out security-sensitive actions. If security checks are performed on bad data, then dangerous data can be missed.

This is the case in this challenge. Can you get the flag?

#lab
