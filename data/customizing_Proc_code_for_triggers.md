[📋 Table of Contents](../toc.md)

---

# Customizing Default Proc Code for Triggers

By importing the udefault.xml file in your misc installation directory, you can access and modify the default Proc code that is supplied by Uniface.

![Caution icon](../images/caution_icon.jpg)Caution:

If you have chosen to generate three-tier applications, and you want to change the names of the Uniface default objects, you must modify the Uniface Application Generator component uugesv08 (the source of which is supplied by Uniface). For more information, see [Customize the Application Generator](Customize_the_Application_Generator.md).

To access default Proc code:

  * Choose Editors ► Startup Shell, then click Triggers to access the default Proc in triggers for the UAPPLDEF default startup shell.

  * Choose Editors ► Model, then select the U model and click Triggers, to access the default Proc in triggers for the entities UBUTTONDEF, UMENUDEF, and USUPERTYPEDEF.

The USUPERTYPEDEF entity contains the default Proc code used for each of the Uniface component subtypes, whose names are based on the pattern UxxxDEF, where xxx is FRM, SVC, RPT, USP, SSV, and ESV, for the component subtypes Form, Service, Report, Server Page, Session Service, and Entity Service, respectively.

  * Choose Editors, then component type, and select one of the component subtype names, for example USVCDEF, to access the default Proc in triggers for each of the individual component subtypes mentioned above.

  * Choose Editors ► Templates ► Component to access the default Proc code for the Entity Service UESVDEF.

**Related Information**  

Uniface Defaults for New Model Objects