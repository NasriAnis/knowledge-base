![](../../Files/Attachments/Pasted%20image%2020260425102612.png)
## UTF-8 (Unicode Transformation Format - 8 bit)

### Overview

- **Year**: 1993
- **Bits**: Variable (1-4 bytes)
- **Characters**: 1,112,064 possible
- **Usage**: Universal encoding, web standard

### How It Works

```
1 byte  : 0xxxxxxx              (ASCII compatible: 0-127)
2 bytes : 110xxxxx 10xxxxxx     (128-2,047)
3 bytes : 1110xxxx 10xxxxxx 10xxxxxx (2,048-65,535)
4 bytes : 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx (65,536+)
```

### Examples

#### Single Byte (ASCII compatible)

```
'A' = 0x41 = 01000001 (1 byte)
'5' = 0x35 = 00110101 (1 byte)
```

#### Two Bytes

```
'é' (U+00E9)
Binary: 11000011 10101001
Hex: 0xC3 0xA9
```

#### Three Bytes

```
'€' (U+20AC)
Binary: 11100010 10000010 10101100
Hex: 0xE2 0x82 0xAC

'中' (U+4E2D)
Binary: 11100100 10111000 10101101
Hex: 0xE4 0xB8 0xAD
```

#### Four Bytes

```
'🎉' (U+1F389)
Binary: 11110000 10011111 10001110 10001001
Hex: 0xF0 0x9F 0x8E 0x89
```

### Advantages

✅ Backward compatible with ASCII ✅ Space-efficient for English text ✅ Self-synchronizing (can find character boundaries) ✅ No byte order issues

---

## UTF-16

### Overview

- **Bits**: 16-bit minimum (2 or 4 bytes)
- **Usage**: Windows internals, Java, JavaScript strings

### How It Works

```
BMP characters (U+0000 to U+FFFF): 2 bytes
Other characters: 4 bytes (surrogate pairs)
```

### Examples

#### Two Bytes

```
'A' (U+0041)
BE: 0x00 0x41  (Big Endian)
LE: 0x41 0x00  (Little Endian)

'中' (U+4E2D)
BE: 0x4E 0x2D
LE: 0x2D 0x4E
```

#### Four Bytes (Surrogate Pairs)

```
'🎉' (U+1F389)
BE: 0xD8 0x3C 0xDF 0x89
LE: 0x3C 0xD8 0x89 0xDF
```

### BOM (Byte Order Mark)

```
UTF-16 BE: 0xFE 0xFF (at file start)
UTF-16 LE: 0xFF 0xFE (at file start)
```

---

## UTF-32

### Overview

- **Bits**: 32-bit (always 4 bytes)
- **Usage**: Internal processing, rarely for storage

### Examples

```
'A' (U+0041)
BE: 0x00 0x00 0x00 0x41
LE: 0x41 0x00 0x00 0x00

'中' (U+4E2D)
BE: 0x00 0x00 0x4E 0x2D
LE: 0x2D 0x4E 0x00 0x00

'🎉' (U+1F389)
BE: 0x00 0x01 0xF3 0x89
LE: 0x89 0xF3 0x01 0x00
```

### Trade-offs

✅ Simple: One character = one unit ✅ Fast random access ❌ Wastes space (4 bytes per character)

---

## Unicode ranges

```
Range           | Description
----------------|----------------------------------------
U+0000-U+007F   | Basic Latin (ASCII)
U+0080-U+00FF   | Latin-1 Supplement
U+0100-U+017F   | Latin Extended-A
U+0180-U+024F   | Latin Extended-B
U+0250-U+02AF   | IPA Extensions
U+0370-U+03FF   | Greek and Coptic
U+0400-U+04FF   | Cyrillic
U+0530-U+058F   | Armenian
U+0590-U+05FF   | Hebrew
U+0600-U+06FF   | Arabic
U+0E00-U+0E7F   | Thai
U+1100-U+11FF   | Hangul Jamo (Korean)
U+3040-U+309F   | Hiragana (Japanese)
U+30A0-U+30FF   | Katakana (Japanese)
U+4E00-U+9FFF   | CJK Unified Ideographs
U+AC00-U+D7AF   | Hangul Syllables (Korean)
U+1F300-U+1F5FF | Miscellaneous Symbols and Pictographs
U+1F600-U+1F64F | Emoticons
U+1F680-U+1F6FF | Transport and Map Symbols
U+1F900-U+1F9FF | Supplemental Symbols and Pictographs
```

## Which one to use

### Quick Decision Guide

```
Choose ASCII if:
→ Only English letters, numbers, basic symbols
→ Maximum compatibility needed

Choose UTF-8 if:
→ International text
→ Web applications
→ Modern systems
→ Default choice for most projects

Choose Latin-1 if:
→ Legacy Western European system
→ File size critical (vs UTF-8)
→ Only Western European characters

Choose UTF-16 if:
→ Windows API programming
→ Java/C# internal strings
→ JavaScript string manipulation

Choose UTF-32 if:
→ Need constant-time character indexing
→ Memory not a concern
```

---

### Memory Usage Comparison

```
Text: "Hello 世界 🎉"

ASCII:     N/A (can't represent all characters)
Latin-1:   N/A (can't represent all characters)
UTF-8:     17 bytes (5 + 1 + 6 + 1 + 4)
UTF-16:    22 bytes (10 + 2 + 4 + 2 + 4)
UTF-32:    40 bytes (20 + 4 + 8 + 4 + 4)
```

---

### Common File Signatures

```
UTF-8 BOM:    EF BB BF
UTF-16 BE:    FE FF
UTF-16 LE:    FF FE
UTF-32 BE:    00 00 FE FF
UTF-32 LE:    FF FE 00 00
```

#### Detecting Encoding in Files

```bash
# Linux/Mac
file -i myfile.txt   # on Mac: file -I
file --mime-encoding myfile.txt

# Using chardet (Python)
chardetect myfile.txt
```

---
