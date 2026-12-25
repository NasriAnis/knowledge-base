The one-time pad is a symmetric encryption scheme that is **theoretically perfect** — meaning it's provably unbreakable when used correctly. It's the only encryption system with this property.

#### How it works

1. You have a plaintext message (as bytes/bits)
2. You generate a **random key** that is the **same length** as the message
3. You XOR each byte of the plaintext with the corresponding byte of the key:

```
ciphertext = plaintext XOR key
plaintext  = ciphertext XOR key
```

Example with bits:

```
plaintext:  1 0 1 1 0 1 0 0
key:        0 1 1 0 1 1 0 1
            ─────────────────
ciphertext: 1 1 0 1 1 0 0 1
```

#### The three rules (all must hold)

| Rule                                   | Why it matters                              |
| -------------------------------------- | ------------------------------------------- |
| Key must be **truly random**           | Pseudorandom keys break perfect secrecy     |
| Key must be **as long as the message** | Reuse or stretching introduces patterns     |
| Key must **never be reused**           | Reuse is catastrophically fatal (see below) |

---

This is the classic **two-time pad** attack. If you encrypt two messages with the same key:

```
C1 = M1 XOR K
C2 = M2 XOR K

C1 XOR C2 = M1 XOR M2  ← key cancels out!
```

Now an attacker has `M1 XOR M2`, and with known-plaintext assumptions or frequency analysis on natural language, they can recover both messages. This is exactly how the **VENONA project** broke Soviet OTP traffic — operators reused key pages.
