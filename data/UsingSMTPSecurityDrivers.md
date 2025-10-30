[📋 Table of Contents](../toc.md)

---

# Using SMTP Security Drivers

The following steps demonstrate how you can use UPOPMAIL component operations to call an SMTP security driver from Proc. The code examples use the SMTP Auth Login driver provided by Uniface.

To use SMTP security drivers in your application:

  1. Configure the Uniface application so that it can locate the security driver. In the [USER_3GL ] section of the application assignment file, declare the entry point of the driver. 

For example:
         
         [USER_3GL]
         InstallDir\bin\uauthlogin(UAuthLoginSMTP)

  2. Set the security context by activating the SetSecurity operation of the UPOPMAIL component. For example:
         
         ;Place a security driver into the security context:
         
         SS_PROPERTIES = "SMTP=UAuthLoginSMTP;USE=opt"
         SS_PARAMETERS = "USER=smtp_username;PASSWORD=smtp_password"
         
         activate $UPOP_INST$.SetSecurity(SS_PROPERTIES, SS_PARAMETERS)
         if ($status < 0)
               done
         endif

  3. Verify that the driver has been correctly added to the security context.
         
         ; Check that there is a driver in the security context
         GS_PROPERTIES = "SMTP="
         
         activate $UPOP_INST$.GetSecurity(1, GS_PROPERTIES, RTINFO)
         if ($status != 0)
            done
         endif

         ; The returned properties should be the same
         if (GS_PROPERTIES != SS_PROPERTIES)
            done
         endif
         
         ; Check the runtime information
         
         getitem/id ITEM_VALUE, RTINFO, "INUSE"
         if (ITEM_VALUE != "FALSE")
            done
         endif

  4. Logon to the SMTP servier using the LogonSMTP operation.
         
         ; Log on using the security context
         
         activate $UPOP_INST$.LogonSMTP("smtp_server", "", "")
         if ($status != 0)
            done
         endif

  5. Once the connection is established, you can continue to obtain information about the security context.
         
         ; Check that there is a driver in the security context
         GS_PROPERTIES = "SMTP="
         
         activate $UPOP_INST$.GetSecurity(1, GS_PROPERTIES, RTINFO)
         if ($status != 0)
            done
         endif
         
         ; Check the runtime information
         getitem/id ITEM_VALUE, RTINFO, "INUSE"
         if (ITEM_VALUE != "TRUE")
            done
         endif

**Related Information**  

[Security Context for SMTP](SMTP_SecurityContext.md "A security context is the complete security environment required for a secure connection to a mail server.")

[UPOPMAIL](POPMAIL_componentIntro.md "UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.")

[[USER_3GL]](USER_3GL_D79F549DEBB80ED75C694906D46F5ACD.html "Assignments in the section \[USER_3GL\] specify the Uniface 3GL extensions to be made available to Uniface.")