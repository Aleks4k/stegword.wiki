# Future Improvements

Although the current version of Stegword is functional, there are several realistic ways it could be improved.

## 1. Replace PBKDF2 with Argon2id

PBKDF2 is a valid and widely used password-based key derivation approach, but a stronger modern choice for password resistance would be **Argon2id**.

This would improve resistance against offline brute-force attacks by adding memory-hardness.

## 2. Add Authenticated Header Handling

At the moment, the header is parsed separately from the encrypted payload.

A future version could include stronger protection of header metadata, for example through:
- authenticated associated data

That would improve tamper resistance.

## 3. Adaptive Steganographic Embedding

The current implementation uses RGB channel LSB embedding.

A more advanced version could choose embedding positions more adaptively, for example favoring:
- noisy image regions
- textured areas
- perceptually less sensitive regions

That would improve resistance against statistical steganalysis.

## 4. Better Export of Decrypted Messages

The current UI displays the recovered plaintext in a dialog.

A future version could support:
- copying to clipboard
- saving decrypted text to file
- exporting message history

## 5. Better Release Packaging

The current release target is a runnable JAR.

Future improvements could include:
- native packaging
- platform-specific builds
- easier distribution for non-technical users

## 6. More Format Support

The project currently supports only PNG.

A future version could explore:
- stronger PNG-specific handling
- support for other lossless formats
- format-specific warnings and restrictions

## 7. More Extensive Testing

The project already includes a good base of automated tests, but it could be expanded with:
- larger payload stress tests
- benchmarking
- corruption/fuzz tests
- more negative-path decryption tests

## 8. Better User Experience

Possible GUI improvements:
- save-location selection
- image preview
- clearer encryption summary
- progress indicator
- help/about section

## 9. Better Detection Resistance

The current system prioritizes **confidentiality of message content** over perfect undetectability.

A future version could place greater emphasis on:
- randomizing or protecting header placement
- more advanced distribution strategies
- avoiding detectable structural patterns

## Final Note

These improvements are intentionally listed as future possibilities, not missing “bugs”.

For the scope of a student project, the current implementation already demonstrates a complete working system with:
- encryption
- decryption
- payload embedding
- payload extraction
- automated testing
- modular namespace structure