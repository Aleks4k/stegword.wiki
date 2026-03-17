# Technical Challenges and Learning Process

This project involved several practical and conceptual challenges. Most of them were not about writing large amounts of code, but about making multiple low-level parts work together correctly.

## 1. Separating Steganography from Cryptography

One of the first important design decisions was understanding that the project actually contains two different security-related problems:

- **protecting the message**
- **hiding the encrypted payload inside the image**

Those two goals are related, but not identical.

A system can:
- hide data but encrypt it poorly
- encrypt data well but hide it badly

The final design intentionally treats **cryptography** and **steganography** as separate layers:
- the message is protected through password-derived AES-GCM encryption
- the encrypted bytes are then hidden through LSB embedding

That separation also influenced the final namespace structure.

---

## 2. Header Design

A major challenge was deciding what the header should contain.

The decryption process cannot work unless it knows:
- whether GZIP was used
- how many encrypted bytes must be extracted
- which salt was used

This led to a fixed-size header containing:
- version
- gzip flag
- encrypted message length
- salt

The project uses a deterministic header layout because decryption must always know where to start.

---

## 3. Optional Compression

Compression sounds simple at first, but small messages often become larger when compressed.

That created an important design question:

- always compress
- never compress
- or compress only when beneficial

The final solution was to compare:
- original UTF-8 bytes
- GZIP-compressed bytes

and then keep whichever version is smaller.

This required adding a gzip flag into the header so the decryption side knows whether decompression is necessary.

---

## 4. Position Tracking

Another challenge was preventing repeated writing to the same RGB channel.

Since each pixel can hold up to three hidden bits, the project needed a lightweight way to remember:
- whether R is used
- whether G is used
- whether B is used

This led to the `positions` array design, where:
- one byte stores state for four pixels
- each pixel uses two bits of state

That was an important implementation detail because it avoided wasting memory while still keeping the embedding logic deterministic.

---

## 5. Synchronizing Write and Read Logic

The encryption side and decryption side must reconstruct exactly the same sequence of pseudo-random candidate positions.

Even a very small mismatch can break the entire extraction process.

This meant that both sides had to use the same:
- HMAC-based candidate generation
- counter progression
- byte offsets inside HMAC blocks
- candidate rejection rules
- position-state updates

One of the more subtle parts of the implementation was ensuring that reading and writing stay perfectly synchronized.

---

## 6. Modulo Bias

When converting random 32-bit values into pixel indices, a simple modulo operation introduces slight bias unless the pixel count divides the random space exactly.

That is a subtle issue, but it matters if the goal is to keep candidate distribution as fair as possible.

To address this, the project introduces **rejection sampling**:
- invalid tail values are discarded
- only unbiased mappings are accepted

This made the random selection logic more mathematically correct.

---

## 7. Password-Based Security

Another important lesson was that strong algorithms alone are not enough if password quality is poor.

Even with:
- PBKDF2
- HKDF
- AES-GCM

the system still fundamentally depends on the quality of the password chosen by the user.

This reinforced an important practical security lesson:

> a good design can still be weakened by poor human input

That is why password validation and strong-password assumptions matter.

---

## 8. Working with Images Efficiently

Repeated use of `getRGB` and `setRGB` would have made pixel manipulation slower and more cumbersome.

A better approach was to access the raw pixel integer array through `DataBufferInt`, modify pixel values in memory, and save the image once at the end.

This was both simpler for low-level bit manipulation and more efficient for the embedding process.

---

## 9. Testing Low-Level Logic

Another challenge was testing parts of the system that are easy to break but hard to inspect manually.

For example:
- header parsing may fail because of one incorrect bit
- decryption may fail because random position generation is slightly misaligned
- state tracking may fail because one channel is marked incorrectly

That is why automated tests became a very important part of the development process.

The tests helped verify:
- crypto roundtrip
- header roundtrip
- random stego write/read logic
- full encrypt/decrypt flow

---

## 10. Learning Outcome

The project was valuable because it connected several different areas into one coherent system:

- functional programming in Clojure
- GUI development
- byte-level programming
- password-based cryptography
- authenticated encryption
- steganography
- software testing

More importantly, it showed that small implementation details matter a lot when building systems that operate on bits, bytes, and deterministic reconstruction logic.