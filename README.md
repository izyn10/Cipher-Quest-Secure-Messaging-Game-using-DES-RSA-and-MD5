# CipherGame

This project is to develop an interactive game that demonstrates how three classic cryptographic algorithms work together to protect a message: the Data Encryption Standard (DES) for symmetric encryption, RSA for public-key encryption and key exchange, and MD5 for message hashing and integrity checking. The game will teach users, through a series of challenges, how a secret message is encrypted, how the secret key is delivered safely, and how the receiver can detect whether the message was altered on the way.

You are required to design and develop a game in which the player acts as a secret agent who must send and receive a protected message. The game should be interactive and teach users the following steps in a fun way:
1. RSA Key Pair Generation (Public and Private keys)
2. DES Key Generation and Message Encryption
3. Secure Key Exchange of the DES key using RSA
4. Message Hashing using MD5
5. Decryption and Integrity Verification

Your game must have its own unique identity (theme, storyline and name) and may be developed as either a text-based (CLI) or GUI-based using Python, Java, or any other programming language you're comfortable with. The core steps of DES, RSA and MD5 must be implemented by your
group; built-in cryptographic libraries may only be used to verify that your results are correct.
By completing this assignment, you will:
- Understand the internal steps of DES: key schedule (PC-1, PC-2, left shifts), initial permutation, 16 Feistel rounds (expansion, XOR, S-boxes, permutation) and final permutation.
- Understand the steps in RSA algorithm: prime numbers, modulus, public/private key,
encryption and decryption, and its use in delivering a symmetric key.
- Understand how MD5 produces a 128-bit message digest and how hashing is used to check message integrity.
- Apply programming skills to develop an interactive game that combines symmetric encryption, asymmetric encryption and hashing.
