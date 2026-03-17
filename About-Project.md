# About Project

## About

Stegword is a student project focused on combining **cryptography** and **steganography** inside a single desktop application.

The idea behind the project is simple:

- a user chooses a PNG image
- enters a password
- types a message
- the application creates a new PNG image with the encrypted message hidden inside it

The same application can later extract and decrypt the hidden message if the correct password is provided.

## Main Goal

The main goal of the project is **confidentiality of the hidden message**.

This project is **not** designed as a perfect anti-forensics or invisible steganography system.  
If an attacker has both the original image and the modified image, they can detect that changes were made. However, the design goal is that the **content of the message remains unreadable without the correct password**.

In other words, the project prioritizes:

1. **message secrecy**
2. **deterministic and understandable implementation**
3. **clear separation of responsibilities in code**

## Why This Project?

This project was chosen because it allows the combination of several important topics:

- binary data representation
- bit-level manipulation
- password-based key derivation
- authenticated encryption
- steganographic data embedding
- desktop GUI development in Clojure
- automated testing

It is a good example of a project where the final result looks simple from the outside, but internally requires careful coordination between multiple layers of logic.

## Current Scope

The current version of the project supports:

- selecting a PNG file
- validating the selected file
- validating password and message input
- encrypting text messages
- embedding encrypted bytes into image pixels
- decrypting previously embedded messages
- showing results through a GUI
- running automated tests

## What the Project Is Not Trying to Be

This project is not intended to be:

- a production-ready steganography tool
- a system resistant to all forms of steganalysis
- a format that survives resizing, JPG conversion, or cropping
- a native executable packaging solution

The focus is educational clarity and functional correctness.

## Demo Scope

For the purposes of the student project, the implemented version demonstrates:

- end-to-end encryption flow
- end-to-end decryption flow
- custom binary header format
- pseudo-random bit embedding and extraction
- automated testing across multiple layers of the application

That scope is sufficient to demonstrate both conceptual understanding and a working implementation.