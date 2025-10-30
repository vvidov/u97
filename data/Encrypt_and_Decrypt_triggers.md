[📋 Table of Contents](../toc.md)

---

# Call-Out From Encrypt and Decrypt Triggers

You can use the Encrypt and Decrypt triggers to encrypt data before storing and to decrypt data after retrieval. The Encrypt and Decrypt triggers typically (although not necessarily) call out to 3GL functions to do their job.

The Encrypt and Decrypt triggers can be defined at field level (not at entity level) to specify data processing to be done before storing a field (decrypt) and after it has been retrieved (decrypt). 

For a given field, each of the Encrypt and Decrypt triggers should perform the inverse of the functionality of the other. In other words, applying the Encrypt-Decrypt operations, followed by the Decrypt-Encrypt operations, should result in the same data you started with.

This example illustrates the use of the Encrypt and Decrypt triggers to encrypt a string field in the database. As a simple encryption, we will use the ROT13 algorithm, which consists of shifting every letter 13 positions up in the alphabet, cycling down to a once we go past z. Note that if you do this twice, you have the same data again, so the operation can be used for both encryption and decryption. 

![Caution icon](../images/caution_icon.jpg)Caution:

The ROT13 algorithm protects only against accidental or casual reading, and should not be used as an alternative for industry-standard encryption methods such as DES, BASE-64, or MD5.

  1. In the CONV signature (described in [Call-Out Using activate](Call_out_using_activate.md "Call-out using the activate statement is the preferred way of calling 3GL functions from Uniface Proc code. It is a bit more work than using perform, but it has many benefits, such as the ability to activate named operations, pass parameters, and execute operations remotely.")), define a new operation named ROT13, type void, literal name ROT13, and one String IN/OUT parameter. Compile the signature and update the URR file.

  2. In the source acttest.c, described in that same section, add this C code:
         
         #include <h3gl.h>
         EXPORT void ROT13 (char *data)
         {
         char *p;
         
         for ( p=data; *p; p++ )
         {
         if ( (*p >='A' && *p <='M')
         || (*p >='a' && *p <='m') )
         (*p) += 13;
         else
         if ( (*p >='N' && *p <='Z')
         || (*p >='n' && *p <='z') )
         (*p) -= 13;
         }
         }

  3. Compile the C source and create the shared library acttest using the command appropriate for your operating system. Refer to Appendix Compile and Link Commands.

  4. Add the following entry to your assignment file:
         
         [USER_3GL]
         acttest(ROT13)

or on non-Windows platforms:
         
         [USER_3GL]
         acttest(USROT13CONV)

  5. Using the entity MYENT (defined in [Activate Using Occurrence and Entity Parameters](Activate_using_occurrence_and_entity_parameters.md "When you activate a 4GL service, you have the possibility to pass parameters of type OCCURRENCE and ENTITY. The same possibility exists when activating a 3GL function, although 3GL code has no notion of a Uniface occurrence or entity.")), we will store the DESC field encrypted into the database. To do this, in both the Encrypt and Decrypt triggers in the model definition of MYENT, enter this Proc code:
         
         activate "conv".rot13(desc)

  6. Create a simple form for this entity, compile and run it, and do a ^RETRIEVE. You will see that newly stored data will be encrypted in the database or data file. Previously stored data is now being displayed in ROT13-encrypted form, because it was not encrypted when it was stored, but it is now being decrypted when it is read. 

It is also possible to use perform rather than activate. The C code would then be as follows:

    #include <h3gl.h>
    EXPORT int ROT13 ()
    {
    char *p;
    char buf[10];
    int len;
    
    len = ufget((unsigned char*)"DESC", (unsigned char*)buf, sizeof(buf)-1);
    buf[len] = 0;
    
    for ( p=buf; *p; p++ )
    {
    if ( (*p >='A' && *p <='M')
    || (*p >='a' && *p <='m') )
    (*p) += 13;
    else
    if ( (*p >='N' && *p <='Z')
    || (*p >='n' && *p <='z') )
    (*p) -= 13;
    }
    
    ufput((unsigned char*)"DESC.MYENT", (unsigned char*)buf);
    return 0;
    }

and the calling Proc code would be as follows in both triggers:

    perform "ROT13"

**Related Information**  

[Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.")

[Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.")