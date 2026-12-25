## Latin-1 (ISO-8859-1)

### Overview

- **Bits**: 8-bit (single byte)
- **Characters**: 256 total
- **Usage**: Western European languages

### Character Ranges

```
0-127   : Same as ASCII
128-159 : Control characters
160-255 : Western European characters
```

### Examples

```
Character | Decimal | Hex  | Description
----------|---------|------|------------------
é         | 233     | 0xE9 | e with acute
ñ         | 241     | 0xF1 | n with tilde
ü         | 252     | 0xFC | u with umlaut
£         | 163     | 0xA3 | Pound sign
©         | 169     | 0xA9 | Copyright
```

### File Comparison

```
Text: "café"

ASCII:    63 61 66 65 3F     (? replaces é)
Latin-1:  63 61 66 E9        (4 bytes)
UTF-8:    63 61 66 C3 A9     (5 bytes)
```

### Limitations

❌ Cannot represent: 中, ℃, €, 🎉 ✅ Good for: French, Spanish, German, Portuguese

---
## Other Common Encodings

### Windows-1252 (CP-1252)

```
Similar to Latin-1 but uses 128-159 range:

€ = 0x80
‚ = 0x82
„ = 0x84
… = 0x85
™ = 0x99
```

### ISO-8859-15 (Latin-9)

```
Like Latin-1 but includes:
€ (Euro) = 0xA4  (replaces ¤)
Š = 0xA6
š = 0xA8
Ž = 0xB4
ž = 0xB8
```

---

## Practical Encoding Issues

### Mojibake (Corrupted Text)

```
Original: "café"

Written as UTF-8, read as Latin-1:
café → cafÃ©

Written as Latin-1, read as UTF-8:
café → caf� (replacement character)
```

### Python Examples

```python
# Encoding
text = "café"
utf8_bytes = text.encode('utf-8')      # b'caf\xc3\xa9'
latin1_bytes = text.encode('latin-1')  # b'caf\xe9'

# Decoding
utf8_bytes.decode('utf-8')     # "café" ✓
utf8_bytes.decode('latin-1')   # "cafÃ©" ✗ (mojibake)

# Check encoding
import chardet
chardet.detect(utf8_bytes)     # {'encoding': 'utf-8'}
```

### JavaScript Examples

```javascript
// String to bytes
const text = "café";
const utf8 = new TextEncoder().encode(text);
// Uint8Array [99, 97, 102, 195, 169]

// Bytes to string
const decoded = new TextDecoder('utf-8').decode(utf8);
console.log(decoded); // "café"

// Check byte length vs character length
"café".length;              // 4 (characters)
new Blob(["café"]).size;    // 5 (UTF-8 bytes)
```

---


## Common Encoding Conversions

### Command Line Tools

#### iconv (Linux/Mac)

```bash
# Convert from Latin-1 to UTF-8
iconv -f ISO-8859-1 -t UTF-8 input.txt > output.txt

# Convert from Windows-1252 to UTF-8
iconv -f WINDOWS-1252 -t UTF-8 input.txt > output.txt

# List available encodings
iconv -l
```

#### dos2unix / unix2dos

```bash
# Convert Windows line endings (CRLF) to Unix (LF)
dos2unix file.txt

# Convert Unix line endings to Windows
unix2dos file.txt
```

### Programming Examples

#### Python

```python
# Read file with specific encoding
with open('file.txt', 'r', encoding='latin-1') as f:
    content = f.read()

# Write with different encoding
with open('output.txt', 'w', encoding='utf-8') as f:
    f.write(content)

# Convert bytes
data = b'caf\xe9'
text = data.decode('latin-1')  # "café"
utf8_data = text.encode('utf-8')  # b'caf\xc3\xa9'

# Handle errors
data.decode('utf-8', errors='ignore')    # Skip invalid bytes
data.decode('utf-8', errors='replace')   # Replace with �
```

#### Node.js

```javascript
const fs = require('fs');
const iconv = require('iconv-lite');

// Read Latin-1 file
const buffer = fs.readFileSync('file.txt');
const text = iconv.decode(buffer, 'latin1');

// Write as UTF-8
fs.writeFileSync('output.txt', text, 'utf8');

// Convert encodings
const latin1Buffer = iconv.encode('café', 'latin1');
const utf8Buffer = iconv.encode('café', 'utf8');
```

#### Java

```java
import java.nio.charset.*;
import java.nio.file.*;

// Read with specific encoding
String content = Files.readString(
    Paths.get("file.txt"), 
    StandardCharsets.ISO_8859_1
);

// Write with different encoding
Files.writeString(
    Paths.get("output.txt"), 
    content, 
    StandardCharsets.UTF_8
);

// Convert bytes
byte[] latin1 = "café".getBytes(StandardCharsets.ISO_8859_1);
String text = new String(latin1, StandardCharsets.ISO_8859_1);
byte[] utf8 = text.getBytes(StandardCharsets.UTF_8);
```

---

## Key Takeaways

1. **UTF-8 is the modern standard** - use it unless you have a specific reason not to
2. **ASCII is a subset** - valid ASCII is valid UTF-8
3. **Encoding != Character Set** - UTF-8 and UTF-16 both encode Unicode
4. **Always specify encoding** - when reading/writing files
5. **Byte Order Matters** - for multi-byte encodings (UTF-16, UTF-32)
6. **Test with edge cases** - emoji, accented characters, CJK scripts
7. **BOM is optional for UTF-8** - but useful for UTF-16/32 to tell the endianness
8. **Encoding errors are silent** - always validate your data

---
