[📋 Table of Contents](../toc.md)

---

# Cryptography Support

Uniface supports common cryptographic algorithms for encryption and digital signatures. These include hash values, HMAC codes, block ciphers, RSA, and DSA. 

Using $encode, you can encrypt data and sign digital signatures using your preferred algorithm prior to sending the data. Conversely, you use the $decode Proc function to decrypt data and verify digital signatures. 

Encrypted data can be used to exchange data with web services via SOAP, protect sensitive information in web applications and email, and used to authenticate users and data sources. The algorithm you use should match the way in which you intend to use it. The XML Signature Syntax and Processing standard used by SOAP specifies the DSA and RSA algorithms that can be used to encrypt SOAP messages.

**Subtopics**

  * RSA Asymmetric Key Cryptography  
RSA is an algorithm for asymmetric key cryptography for use in encryption and digital signatures. 
  * Digital Signature Algorithm (DSA)  
DSA is an algorithm for asymmetric key cryptography, defined as a United States Federal Government standard for digital signatures. 
  * [Cryptographic Hash Functions](CryptographicHashFunctions.md)  
Cryptographic hash functions take a string of any length as input and produce a fixed-length hash value. This can be used to verify and authenticate data because any change to the source produces a very different hash value. They are used for information security applications, such as digital signatures and message authentication codes. 
  * Hash Message Authentication Codes (HMAC)  
Hash Message Authentication Codes (HMAC) use a hash function in combination with a secret key to create a message authentication code that can be used to verify the data integrity and authenticity of data. Only systems that also possess the secret key can detect changes to the message content.
  * [Block Ciphers](Block_Ciphers.md)  
A block cipher is an encryption technique which takes a fixed-length block of data (plaintext) and uses a secret key to encrypt the data to a block of encrypted data of the same length (ciphertext). The data can be decrypted with the same key. 

**Related Information**  

[$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.")

[$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.")