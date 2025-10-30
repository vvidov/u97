[📋 Table of Contents](../toc.md)

---

# $USE_AUTH_THREAD

On Unix systems only, creates a single Uniface Router authentication thread to which all authentications will be deferred.

## Syntax

$USE_AUTH_THREAD

## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

The Uniface Router is a multi-threaded application and performs user name authentication from all the threads that are handling client requests. It does this in a thread-safe way. 

If your security package states that authentication may only be performed from one thread, you can use this setting to create a single authentication thread to which all authentications will be deferred.

## Example: $USE_AUTH_THREAD

     [SETTINGS]
    $USE_AUTH_THREAD