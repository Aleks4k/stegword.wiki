# Stegword Wiki

Welcome to the **Stegword** wiki.

This wiki documents the architecture, design decisions, encryption flow, steganographic embedding logic, and testing strategy behind the project.

Stegword is a desktop application written in **Clojure** for hiding encrypted text messages inside **PNG** images. The project combines:

- **cryptography**, to keep the message unreadable without the correct password
- **steganography**, to hide encrypted data inside image pixels

The project is designed primarily around **message confidentiality**.  
Even if an attacker suspects that the image was modified, the hidden content should remain unreadable without the correct password.

## What this wiki covers

This wiki is organized into a few focused pages:

1. **About Project** – project idea, scope, and goals
2. **Architecture** – namespace structure and responsibility split
3. **Encryption and Steganography Logic** – full algorithm walkthrough
4. **Testing and Validation** – what is tested and why
5. **Technical Challenges and Learning Process** – practical development difficulties and lessons learned
6. **Future Improvements** – realistic next steps for the project

## Quick Summary

Current implementation includes:

- desktop GUI built with **Seesaw**
- encryption and decryption support
- password-based key derivation
- AES-GCM authenticated encryption
- optional GZIP compression when beneficial
- custom binary header
- pseudo-random payload embedding into RGB channel LSBs
- automated tests for validation, crypto, image, stego, and actions flow

## Navigation

- [[About Project]]
- [[Architecture]]
- [[Encryption and Steganography Logic]]
- [[Testing and Validation]]
- [[Technical Challenges and Learning Process]]
- [[Future Improvements]]