[📋 Table of Contents](../toc.md)

---

# 3GL Encryption Functions

The encryption functions used by the security driver are delivered with the Uniface 3GL libraries.

The definitions are provided in the C include file unienc.h (located in InstallDir\3gl\include\). 

For more information, see Uniface and 3GL.

**Subtopics**

  * UBase64Enc  
Encode a null terminated string in Base64 format. 
  * UBase64Dec  
Decode a null terminated Base64 encoded string to string. 
  * URawToB64  
Encode raw data in Base64 format
  * UB64ToRaw  
Decode a null terminated Base64 encoded string to raw data.
  * [create_DESkey](create_DESkey.md)  
Turn a string of 7 bytes into a DES key by adding an odd-parity bit for every 7 bits. The result is 8 bytes long; in each byte, the bit with the lowest significance is the parity bit.
  * [DESencrypt](DESencrypt.md)  
Encode 8 bytes of data in DES format
  * [DESdecrypt](DESdecrypt.md)  
Decode 8 bytes of data in DES format
  * HMAC_MD5digest  
Produce a HMAC digest for the purpose of message authentification using MD5 as hashing function.
  * MD4digest  
Produce an MD4 message digest.
  * MD5digest  
Produce an MD5 message digest.