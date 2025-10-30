[📋 Table of Contents](../toc.md)

---

# /lis

Produce compile listings of Proc modules for components, startup shells, menus, and global Proc. 

/lis{= 1 | 2} 

## Used With

  * [/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.")

  * [/app](app.md "Compile startup shells.")

  * [/cpt](cpt.md "Compile all components, including forms, reports, server pages, services, entity services, and session services.")

  * [/esv](esv.md "Compile Uniface entity service components.")

  * [/frm](frm.md "Compile Uniface form components.")

  * [/lib](lib.md "Compile global Procs and variables in a library.")

  * [/men](men.md "Compile menu bars, menus, and menu items.")

  * [/rpt](rpt.md "Compile Uniface report components.")

  * [/ssv](ssv.md "Compile Uniface session service components.")

  * [/svc](svc.md "Compile Uniface service components.")

  * [/usp](usp.md "Compile static server pages.")

## Parameters

Table 1. Proc Listing LevelValue | Meaning  
---|---  
1 |  Generates a basic Proc listing with no precompiler directives.  
2 | Generates a Proc listing that includes precompiler directives  
  
## Description

If you do not specify a listing level, level 1 is used.

If the /inf subswitch is used with /lis=2, the Proc listing includes additional compilation error, warning, and info messages.

**Related Information**  

[Proc Listings](ProcListings.md "A Proc listing is an ASCII file containing a concatenated list of all the compiled Proc in a component, startup shell, menu, or global Proc. Separate Proc listings are generated for Proc in entity collection and entity occurrence triggers.")

[Generate and View Proc Listings](generateAndViewProcListing.md "You can configure Uniface to generate Proc listings by setting Preferences in the Development Environment, setting the $LISTING_LEVEL assignment setting, or using the /lis command line switch.")

[$LISTING_LEVEL](LISTINGLEVEL.md "Produce compile listings of Proc modules.")

[/inf](inf.md "Display the information listing and warning and error messages when compiling.")