[📋 Table of Contents](../toc.md)

---

# uputames

Put an asynchronous message in the input queue of the calling application. 

short uputames (unsigned char* message, long length);

## Parameters

  * messagemessage data to send

  * lengthsize of the message data

![Note icon](../images/note_icon.gif)Note: The maximum length of a message is 255 bytes.

## Return Values

0uputames always returns zero 

## Use

Library yrtl

## Description

uputames places an asynchronous message, containing the specified data, in the input queue of the calling application. If the calling application has code in the Asynchronous Interrupt trigger, either in the startup shell or in the active form, that trigger will be activated, and the data is passed to it in $result, as soon as the application is idle, that is, when it is not reading user input or processing Proc code. Because it can never be guaranteed that the application will process the message, we refrain from using the term sending a message. All this routine does is put the message in a queue. If the application has no code in an Asynchronous Interrupt trigger anywhere, the message will never be seen.

Uniface removes any non-printable characters (ASCII value less than 32 or greater than 127) before placing the received message in $result. This is done because these characters have special meaning in Uniface, and are not generally usable, or even desirable, in Proc code. A message containing non-printable characters should be processed in 3GL code. For this purpose, the service routine ugetames provides the message in its original, unfiltered format.

uputames cannot be used to send an asynchronous message to another application. 

The following example sends data in a C structure. Because of the way the structure members are filled, using strcpy, the structure contains non-printable characters (the zero terminators of the strings). However, these are not transmitted to $result, as the resulting output shows.

    #include <h3gl.h>
    #include <string.h>
    
    EXPORT void send_code_and_description ()
    {
    struct
    {
    char code[6];
    char desc[6];
    } data;
    
    strcpy(data.code, "123");
    strcpy(data.desc, "Desc");
    
    (void)uputames((unsigned char *)&data, sizeof(data));
    }

The Asynchronous Interrupt trigger contains this code 

    message/info "ASYNC> Got async message:[%%$result]"

The output from the Asynchronous Interrupt trigger is 

    ASYNC> Got async message:[123Desc]

**Related Information**  

[ugetames](UGETAMES.md "Get the complete, unfiltered asynchronous message from the input queue.")