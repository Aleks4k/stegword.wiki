# Testing and Validation

Testing was an important part of the project because Stegword contains several low-level operations that are easy to break:

- binary header construction
- bit manipulation
- RGB channel LSB writing
- key derivation
- AES-GCM roundtrip
- random payload embedding and extraction

For that reason, the project includes automated tests across multiple namespaces.

## Test Structure

```text
test/
  app/
    validation_test.clj
    crypto_test.clj
    image_test.clj
    stego_test.clj
    actions_test.clj
    test_runner.clj
```

## Validation Tests

Validation tests cover basic input rules.

These tests verify:
- whether a password satisfies project rules
- whether a message is valid
- whether PNG validation correctly accepts or rejects files

This layer is important because invalid input should be rejected before encryption or decryption logic begins.

---

## Crypto Tests

Crypto tests verify the correctness of the cryptographic pipeline.

These tests include:
- GZIP and GUNZIP roundtrip
- random byte generation length checks
- deterministic key derivation for same password and salt
- different outputs when salt changes
- AES-GCM encrypt/decrypt roundtrip
- decryption failure when ciphertext is modified

These tests help confirm that the message protection layer behaves as expected.

---

## Image Tests

Image tests cover helper logic related to image handling.

These tests verify:
- image capacity calculation
- output path generation
- RGB image loading
- pixel array length consistency

This layer is relatively small, but it is still useful to verify because image helpers are central to the project workflow.

---

## Stego Tests

Stego tests are some of the most important in the project.

They verify:
- header build/parse roundtrip
- positions array size calculation
- marking header pixels as fully used
- writing and reading header from image pixels
- writing and reading encrypted payload using the same random selection logic

These tests are especially valuable because the steganography layer contains the most specialized low-level behavior.

---

## Actions Tests

Actions tests verify complete application flows at a higher level.

These tests include:
- successful encryption
- cancellation flow
- encrypt/decrypt roundtrip
- decryption failure with wrong password
- failure when the message does not fit into the image

This is the closest thing to an integration-test layer in the project.

---

## Why Tests Matter Here

A project like this can appear to work even when one low-level detail is broken.

Examples:
- a single wrong bit in header parsing can break decryption
- mismatched random candidate logic can make encrypted payload unreadable
- incorrect positions tracking can silently corrupt data
- wrong key derivation assumptions can make valid passwords fail

Because of that, testing is not just “extra polish”; it is necessary for confidence in correctness.

---

## Current Test Scope

The project currently includes automated coverage for:

- validation
- crypto roundtrip
- header roundtrip
- stego payload embedding/extraction
- full encrypt/decrypt flow

This gives a solid base for a student project and makes the implementation easier to justify during review or defense.

---

## Limitations of Current Testing

The current tests focus mostly on correctness of logic, not on:

- GUI interaction automation
- performance benchmarking
- large-scale stress testing
- resistance against steganalysis

Those areas are outside the current educational scope, but could be explored later if the project is extended.