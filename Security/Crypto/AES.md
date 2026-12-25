#### Key Parameters

| Parameter  | Value                                           |
| ---------- | ----------------------------------------------- |
| Block size | **128 bits (16 bytes)** — always, no exceptions |
| Key sizes  | **128, 192, or 256 bits**                       |
| Rounds     | 10 / 12 / 14 (depends on key size)              |

The block size is _fixed_ at 128 bits regardless of key size. Key size only affects the number of rounds and the key schedule.

| Key Size | Rounds |
| -------- | ------ |
| AES-128  | 10     |
| AES-192  | 12     |
| AES-256  | 14     |

---

### Padding in AES

Since AES operates on fixed **16-byte blocks**, any message that isn't a perfect multiple of 16 bytes needs to be padded to fill the last block. Padding answers the question: _how do you fill the gap, and how does the receiver know what's real data vs filler?_

---

#### PKCS#7 — The Standard

PKCS#7 (also called PKCS#5 in older contexts) is the padding scheme used in virtually every AES implementation. The rule is simple:

> **Append N bytes, each with the value N, where N is the number of bytes needed to reach the next block boundary.**

```
Block size = 16 bytes

Message = "HELLO" (5 bytes)
Bytes needed = 16 - 5 = 11
Pad byte value = 0x0B (11 in hex)

Result:
48 45 4c 4c 4f 0b 0b 0b 0b 0b 0b 0b 0b 0b 0b 0b
H  E  L  L  O  ↑──────────── 11 bytes of 0x0B ─────────────↑
```

More examples across different message lengths:

```
14 bytes → need 2  → append \x02\x02
13 bytes → need 3  → append \x03\x03\x03
 1 byte  → need 15 → append \x0f × 15
16 bytes → need 16 → append \x10 × 16  ← full extra block!
```

That last case is important — if your message already lands exactly on a block boundary, you still add a **full 16-byte padding block**. This ensures the receiver can always unambiguously strip padding.

---

#### Why a Full Extra Block When Already Aligned?

Without this rule, a message ending in `\x01` would be ambiguous — is that real data, or one byte of padding? The rule guarantees:

- **Padding is always present**
- **The last byte always tells you how many bytes to strip**
- **No ambiguity ever**

On decryption, you read the last byte, verify that many bytes all have that value, then strip them. If the check fails → invalid padding → error.

## ECB mode

AES-[ECB](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Electronic_codebook_\(ECB\)) cryptosystem: an Electronic Codebook Cipher where every block is independently encrypted by the same key. This system is quite simple but, as we will discover here, extremely susceptible to a certain class of attack.

ECB is susceptible to both known and chosen plaintext attack. Because every block is encrypted with the same key, with no other modifications, an attacker can observe identical ciphertext across different blocks that have identical plaintext. Moreover, if the attacker can choose or learn the plaintext associated with some of these blocks, they can carefully build a mapping from known-plaintext to known-ciphertext, and use that as a lookup table to decrypt other matching ciphertext.

```
Plaintext:   [  Block 1  ] [  Block 2  ] [  Block 3  ]
                  ↓               ↓               ↓
            AES_Enc(K)    AES_Enc(K)    AES_Enc(K)
                  ↓               ↓               ↓
Ciphertext:  [ Cipher 1  ] [ Cipher 2  ] [ Cipher 3  ]
```
