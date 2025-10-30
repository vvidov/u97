[📋 Table of Contents](../toc.md)

---

# Generating Services and Reports 

Services and report components are not automatically generated when generating a application components. However, Uniface enables you to customize the Application Generator so that these components can be generated for you.

When generating components, Uniface generates an application consisting of components that are tailored for use within a specific application tier. For example, the server page component and the form component are generated for the presentation tier, session and entities services are generated for the business logic tier.

![Caution icon](../images/caution_icon.jpg)Caution:

Ensure the integrity of your application by modifying the Application Generator before you start developing your applications.

In the Application Generators component-level Defines trigger, the component constant <GENALLTIERS> specifies the components that are generated when the Generate All option is selected for application models and business objects. By listing the values that represent the desired component types, you can specify which components are generated. The order of the values indicates the order in which the component are generated. The values are as follows:

  * 0Form component

  * 1Service component

  * 2Report component

  * 3Entity service component

  * 4Session service component

  * 6Uniface Server Page component

The values are specified in a GOLD separated list. By default, <GENALLTIERS> is defined as follows:

#define GENALLTIERS = 3;4;0;6

This specifies that for the selected application model or business object, an entity service, session service, form, and Uniface Server Page are generated, in the given order. The order is important because the layout of the session service component determines the layout of all the other components, except for the entity service. The other components cannot be generated without the session service.

To generate services and reports: 

  1. Import the Application Generator (uugesv08.xml) and its model defined entities (umeta.xml) from the uniface\misc folder of your installation directory.

  2. Select the component-level Defines trigger.

  3. In the Defines trigger, modify the component constant <GENALLTIERS> so that the required components are generated when the Generate All option is selected for application models and business objects.

To generate all component types, define the component constant as follows:

#define GENALLTIERS = 3;4;0;6;1;2

Note that you must make the Application Generator generate the report and service component after the session service component.

  4. Compile the modified Application Generator. When compiled, the Application Generator is defined to generate the component types specified in its Defines trigger.

Ensure that the Uniface Development Environment can locate the modified Application Generator. If necessary, modify idf.asn to specify the location of uugesv08.frm.

  5. In the Define Entity dialog in your applications model, select the Business Object check box for each entity that is a business object in your application. The components specified in the <GENALLTIERS> constant are only generated from business objects.

  6. Select an application model in the Define Business Object form, an entity in the Define Entity form or a functional subtype in the Define Functional Subtype form.

For business objects, select Edit ► Generate Three Tier Application, and for entities and functional subtypes, select Edit ► Generate all.

All the component types specified by the <GENALLTIERS> constant in the Application Generators component-level Defines trigger are generated from the specified business objects.

**Related Information**  

[Customize the Application Generator](Customize_the_Application_Generator.md)