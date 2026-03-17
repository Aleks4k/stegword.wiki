# Architecture

At a high level, Stegword follows a **small modular architecture**.

The project is intentionally split into several namespaces so that each part of the system has a clear responsibility. The goal is not to introduce unnecessary complexity, but to make the code easier to understand, explain, and test.

## Architectural Overview

The project is divided into the following parts:

- **UI layer** – desktop interaction with the user
- **Actions layer** – high-level encryption/decryption orchestration
- **Crypto layer** – key derivation, compression, and authenticated encryption
- **Image layer** – image loading, saving, and image-specific helpers
- **Stego layer** – header handling, bit logic, and pixel embedding/extraction
- **Validation layer** – password, message, and PNG validation

## Namespace Structure

```text
src/
  app/
    core.clj
    ui.clj
    actions.clj
    crypto.clj
    image.clj
    stego.clj
    validation.clj
```

## Entry Point

### `core.clj`

This namespace is the application entry point.

Its role is intentionally minimal:
- initialize the GUI
- delegate actual application behavior to `ui.clj`

This keeps startup simple and avoids mixing UI initialization with business logic.

## UI Layer

### `ui.clj`

This namespace contains the desktop user interface built with **Seesaw**.

Responsibilities:
- showing dialogs
- choosing PNG files
- prompting for passwords and messages
- displaying encryption/decryption results
- triggering high-level actions

The UI layer does **not** implement cryptographic or steganographic logic directly.  
It only collects input and forwards it to the actions layer.

## Actions Layer

### `actions.clj`

This namespace acts as an **orchestrator**.

Responsibilities:
- coordinate the whole encryption flow
- coordinate the whole decryption flow
- combine crypto, image, and stego operations into a single use-case
- calculate capacity usage and ask the user for confirmation

This layer is intentionally placed between the UI and the low-level logic.  
That makes the flow easier to read and keeps the UI cleaner.

## Crypto Layer

### `crypto.clj`

This namespace contains the cryptographic and compression-related logic.

Responsibilities:
- generating random salt bytes
- GZIP compression and decompression
- PBKDF2-based master key derivation
- HKDF-based derivation of:
  - AES key
  - GCM nonce
  - position-selection key
- AES-GCM encryption
- AES-GCM decryption
- HMAC-SHA256 generation

This namespace is responsible only for transforming bytes securely.  
It does not know anything about pixels, images, dialogs, or GUI components.

## Image Layer

### `image.clj`

This namespace contains helpers for image loading and saving.

Responsibilities:
- reading PNG files into a stable RGB integer image format
- exposing the raw pixel array
- calculating image capacity in bits
- generating output file path
- saving modified images

The reason for isolating this layer is to separate image-format concerns from actual steganographic logic.

## Stego Layer

### `stego.clj`

This namespace contains the actual steganography algorithm.

Responsibilities:
- building and parsing the binary header
- reading/writing single bits from byte arrays
- reading/writing LSB bits in RGB channels
- managing the `positions` tracking array
- embedding the header linearly
- embedding encrypted payload in pseudo-random pixel/channel locations
- extracting encrypted payload using the same pseudo-random logic

This is the core namespace of the hiding and extraction mechanism.

## Validation Layer

### `validation.clj`

This namespace contains lightweight validation rules.

Responsibilities:
- checking password format
- checking whether a message is valid
- verifying PNG signature bytes

Keeping validation separate makes it easier to test and prevents UI code from becoming overloaded with input rules.

## Why This Structure?

This architecture was chosen for a few practical reasons:

1. **Readability**  
   The code is easier to explain because each namespace has a focused purpose.

2. **Testability**  
   Crypto, stego, image, and validation logic can be tested separately.

3. **Maintainability**  
   Changes in one area are less likely to break unrelated logic.

4. **Educational value**  
   For a student project, it is important not only that the code works, but also that the design can be defended and justified.

## Architectural Style

This is not a heavy enterprise architecture with many layers and abstractions.  
It is better described as a **small modular functional design**:

- clear data flow
- explicit transformations
- minimal hidden state
- deterministic logic where possible

That style fits both the project scope and the strengths of Clojure.