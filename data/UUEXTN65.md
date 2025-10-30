[📋 Table of Contents](../toc.md)

---

# Editor Setup

Specify the options for compiling and testing a component. Testing a component provides full database I/O. 

The options you set on this form are saved as local preferences. If you subsequently choose  Utilities  ► Preferences  ► Component Editor , a message prompts you to either copy these preferences or leave them as they were. 

## Fields

  * [Test Component Selection](USE_THIS_FORM.md "The component that starts when File > Test is selected.")

  * [Start Debugger on Start up](Start_Debugger_on_Start_up.md "Select this field if you want Uniface to start the Debugger when it starts testing a component.")

  * [Test URL](TEST_URL.md "URL used to test server pages.")

  * [Compress Component](COMPILE_AND_COMPRESS.md "Determine whether components are compressed during compilation.")

  * [Test After Compile](TEST_AFTER_COMPILE.md "Specify whether the component is tested after it has been compiled without errors.")

  * [Generate Proc Listing](GENERATE_PROC_LISTING.md "Specify whether to generate a Proc listing each time you compile a component, and the type of Proc listing you want.")

  * [Generate Info Messages](GENERATE_INFO_MESSAGES.md "Specify whether compilation information is generated each time you compile a component.")

## How to

  * [Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

  * [Generate and View Proc Listings](generateAndViewProcListing.md "You can configure Uniface to generate Proc listings by setting Preferences in the Development Environment, setting the $LISTING_LEVEL assignment setting, or using the /lis command line switch.")

**Related Information**  

[Restrictions on Testing Client/Server Components](RESTRICTIONS_WHEN_TESTING_A_COMPONENT.md)