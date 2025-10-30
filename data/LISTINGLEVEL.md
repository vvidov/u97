[📋 Table of Contents](../toc.md)

---

# $LISTING_LEVEL

Produce compile listings of Proc modules. 

$LISTING_LEVEL { = } 1 | 2

## Arguments

Table 1. Proc Listing LevelValue | Meaning  
---|---  
1 |  Generates a basic Proc listing with no precompiler directives.  
2 | Generates a Proc listing that includes precompiler directives  
  
## Defaults

Assignment file: |  usys.asn, idf.asn  
---|---  
Section: |  [SETTINGS]  
Default value: |  none  
  
## Description

Use the $LISTING_LEVEL setting to produce compile listings of components, startup shells, menus, and global Proc modules.

If the message level is set to info (using /inf subswitch or the Generate Info Messages preference), the listing includes additional compilation messages, including errors, warnings and info messages.

If this setting is not defined, no listing is generated.

The $LISTING_LEVEL setting is ignored when the /lis command line sub-switch is used.

**Related Information**  

Proc Listings

Generate and View Proc Listings

/lis

/inf