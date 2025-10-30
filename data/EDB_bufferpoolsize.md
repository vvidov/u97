[📋 Table of Contents](../toc.md)

---

# bufferpoolsize

Specifies the size, in bytes, of the buffer pool used to cache pages and to manage transactions.

USYS$EDB_PARAMS bufferpoolsize = Bytes

## Arguments

Bytesnumber of bytes used for the buffer pool; by default, it is set to 640 KB

## Description

A larger buffer pool size improves performance, but also consumes more memory.