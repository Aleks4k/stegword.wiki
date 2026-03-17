# Encryption and Steganography Logic

This page explains the full algorithmic flow of Stegword, from plaintext message input to hidden payload inside a PNG image.

## High-Level Flow

Encryption consists of two major parts:

1. **Cryptographic protection**
   - prepare the message
   - derive keys from password
   - encrypt the payload

2. **Steganographic embedding**
   - build the header
   - embed the header into the image
   - embed the encrypted payload into pseudo-random pixel/channel locations

Decryption performs the same process in reverse.

---

## Encryption Flow

## 1. Convert Message to Bytes

The user enters a message in plain text.

This message is converted to **UTF-8 bytes** so that it can be processed by compression and encryption functions.

---

## 2. Try GZIP Compression

A GZIP-compressed version of the message is created.

Then the application compares:

- original message bytes
- compressed message bytes

If the compressed version is smaller, the compressed bytes are used.  
If not, the original bytes are used.

This keeps the payload as small as possible without forcing compression in cases where it would actually increase size.

A single **gzip flag** is later stored in the header so that decryption knows whether decompression is required.

---

## 3. Generate Salt

A new **16-byte random salt** is generated for every encryption.

This ensures that the same password does not always produce the same derived key material across different messages.

---

## 4. Derive Master Key

From:

- `password`
- `salt`

the system derives a **master key** using **PBKDF2-HMAC-SHA256**.

This slows down brute-force attempts and makes password guessing more expensive.

---

## 5. Derive Specialized Keys

From the master key, the system derives three separate values using HKDF-style expansion:

- `enc` → AES-GCM encryption key (32 bytes)
- `nonce` → AES-GCM nonce (12 bytes)
- `pos` → position-selection key (32 bytes)

The important idea is that one password-derived master value is separated into multiple independent contexts instead of reusing the same bytes for different purposes.

---

## 6. Encrypt the Message

The selected payload bytes (compressed or plain) are encrypted with **AES-GCM**.

This produces:
- encrypted message bytes
- authentication tag

AES-GCM is used because it provides:
- confidentiality
- integrity protection
- tamper detection

If the ciphertext is modified, decryption should fail.

---

## 7. Validate Encrypted Message Length

The header stores encrypted payload length in **4 bytes**.

That means the encrypted message length must fit into an unsigned 32-bit integer.

So the application verifies that:

- encrypted message length ≤ 4294967295

If not, encryption is rejected.

---

## 8. Validate Image Capacity

The image capacity is calculated as:

- `width * height * 3`

because one bit is stored in each RGB channel.

The total number of bits required is:

- header size in bits
- plus encrypted payload size in bits

The application checks whether the image can store the complete payload.

If not, encryption is rejected.

If yes, the user is shown a confirmation dialog that displays:
- used bits
- total image capacity
- percentage of RGB capacity used

---

## Header Format

The header has a fixed size of **21 bytes = 168 bits**.

It contains:

- **7 bits** → version
- **1 bit** → gzip flag
- **32 bits** → encrypted message length
- **128 bits** → salt

The version field is currently `0`.

This header allows the decryption algorithm to know:
- how much data must be extracted
- whether decompression is needed
- what salt to use for key derivation

---

## Why the Header Is Separate

The header must always be readable in a deterministic way before the encrypted payload can be reconstructed.

That is why the header is not written to pseudo-random positions.  
It is written linearly into the beginning of the image.

Without this deterministic header, the application would not know how many encrypted bytes to extract or how to derive the correct keys.

---

## The `positions` Array

A helper byte array named `positions` is used to track which channels of each pixel have already been used.

Its size is based on the number of pixels, where **one byte stores state for four pixels**.

Each pixel uses **2 bits** inside that array.

Possible states are:

- `0` → no channels used yet
- `1` → only R used
- `2` → R and G used
- `3` → R, G and B used

This array is essential because a pixel can store up to three bits, one in each RGB channel, and the algorithm must avoid writing twice into the same channel.

---

## How Pixel State Mapping Works

A pixel is first converted from 2D coordinates into a linear pixel index:

- `pixel-index = y * width + x`

Then the `positions` array groups four pixels into one byte.

That is why position indexing uses integer division by 4.

This allows efficient state tracking without storing a full byte per pixel.

---

## Header Embedding

The header is embedded linearly into the first RGB channel slots of the image.

The order is:

- bit 0 → pixel 0, R
- bit 1 → pixel 0, G
- bit 2 → pixel 0, B
- bit 3 → pixel 1, R
- ...

Only the **least significant bit** of each RGB channel is modified.

The first 168 channel slots are therefore reserved for the header.

That corresponds to:

- `168 / 3 = 56` fully used pixels

These header pixels are marked as fully occupied in the `positions` array so the random payload embedding phase will never reuse them.

---

## Random Payload Embedding

After header embedding, the encrypted payload is embedded pseudo-randomly.

### Position Key

A position-selection key is derived from the master key:

- `pos_key = HKDF(master, "pos", 32)`

### Random Candidate Generation

Pseudo-random pixel candidates are generated using:

- `HMAC(pos_key, counter)`

Each HMAC-SHA256 output gives **32 bytes**.

Those 32 bytes are consumed in chunks of **4 bytes**, meaning one HMAC block produces 8 candidate 32-bit values.

Each 32-bit value is converted into a candidate pixel index.

### Modulo Bias Handling

To avoid modulo bias when mapping 32-bit values into the valid pixel range, **rejection sampling** is used.

If a random 32-bit value falls into the rejected tail range, it is discarded and the next one is used.

This makes pixel selection more uniform.

---

## Candidate Validation Rules

For every payload bit, the algorithm keeps generating/trying candidates until it finds one that is valid.

A candidate pixel is rejected if:

- it belongs to the header region
- all its RGB channels are already used

If the candidate is valid, the algorithm checks the pixel state in the `positions` array and determines the next free channel:

- state `0` → next channel is R
- state `1` → next channel is G
- state `2` → next channel is B

Then the next payload bit is embedded into the LSB of that channel.

---

## LSB Bit Writing Rule

For every bit that needs to be hidden:

- if the target payload bit is `0` and the current LSB is already `0`, nothing changes
- if the target payload bit is `0` and the current LSB is `1`, the bit is cleared
- if the target payload bit is `1` and the current LSB is already `1`, nothing changes
- if the target payload bit is `1` and the current LSB is `0`, the bit is set

After writing the bit, the `positions` array is updated so the same channel will not be reused again.

---

## Why Raw Pixel Arrays Are Used

Instead of repeatedly calling `getRGB` and `setRGB`, the application accesses the underlying integer pixel array directly through `DataBufferInt`.

This is faster and better suited for repeated low-level pixel modifications.

The image is modified in memory and saved only once at the end.

---

## Decryption Flow

Decryption is the reverse of encryption.

## 1. Read Header

The first 168 bits are read linearly from the image.

The header is parsed into:
- version
- gzip flag
- encrypted payload length
- salt

## 2. Validate Header

The application verifies:
- header version is supported
- encrypted payload length is valid
- payload could theoretically fit into the image capacity

## 3. Re-Derive Keys

Using the provided password and extracted salt, the application derives:
- encryption key
- nonce
- position-selection key

## 4. Reconstruct Encrypted Payload

Using the same pseudo-random candidate generation logic, the application reads encrypted payload bits back from the image into a byte array.

The `positions` array is rebuilt in the same initial state, including marking header pixels as already fully used.

## 5. Decrypt with AES-GCM

The reconstructed encrypted bytes are decrypted.

If the wrong password was used or the data was modified, decryption fails.

## 6. Decompress If Needed

If the gzip flag is set, the plaintext bytes are decompressed.

## 7. Convert to UTF-8 String

The final plaintext bytes are converted back to a user-readable string.

---

## Summary

The algorithm can be summarized as:

- prepare message
- optionally compress
- derive key material
- encrypt
- build header
- write header linearly
- write encrypted payload pseudo-randomly
- reconstruct the same path during decryption
- decrypt and optionally decompress

This design gives the project a clear split between:
- deterministic metadata handling
- password-derived pseudo-random payload placement
- authenticated message confidentiality