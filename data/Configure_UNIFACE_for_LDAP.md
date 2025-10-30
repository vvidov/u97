[📋 Table of Contents](../toc.md)

---

# Configure Uniface for LDAP

To configure Uniface to connect to with LDAP, you need to edit the Uniface application assignment file.

  1. In the assignment file, specify the current version for the LDAP connector in the [DRIVER_SETTINGS ] section
         
         [DRIVER_SETTINGS]
         LDP = U1.0
         ; For Linux:
         ; LDP = U2.0

  2. Optionally, specify options to modify the behavior of the LDAP connector using USYS$LDP_PARAMS. For more information, see LDAP Connector Options.

  3. Define the logon path in the [PATHS ] section. 

For example:
         
         $LDP LDP: |

 is the server acting as host, and o=accounting.com is the organization used as the LDAP search base. 

  4. Define entity settings in the [ENTITIES] section to determine at which level of the LDAP tree entries are stored.. 

Entity settings in the assignment file have the following syntax:
         
         Entity.Model = Entity@Tree.Model

For example:
         
         person.ldap = person@ou=People,o=name.com.*

If this information is not specified, the path search base is used, in which case all database operations default to this level in the LDAP tree. Searches start here and new entries are stored at this level. 

Due to the nature of LDAP, the LDAP connector tries to store updated entries at this level even when they have been retrieved from a different level. To circumvent this behavior, it is possible to use entity redirecting to store entries at the correct level. 

Consider an LDAP tree which is structured as follows:
         
         o=accounting.com
         ou=people ou=finance

The following settings ensure that the person entity is stored at the search base level, while the person2 entity is redirected to another node.
         
         [PATHS]
         $LDP = LDP:
         
         [ENTITIES]
         person.ldap  = $ldp:person@o=accounting.com
         person2.ldap = $ldp:person@ou=people,o=accounting.com
         *.ldap       = $ldp:*.*

**Related Information**  

LDAP