[📋 Table of Contents](../toc.md)

---

# Create a New Version of the Uniface Defaults

To customize the Uniface defaults:

  1. Import udefault.xml from the \uniface\misc folder of your installation directory.

  2. Modify the source code of the default application model or the default components according to your requirements.

  3. You must modify the Application Generator if you change the names of the Uniface defaults. This enables the Application Generator to use new versions of the Uniface defaults when applications are created or generated.

Do the following to implement a new version of the Uniface defaults:

     * Import the Application Generator (uugesv08.xml) and its model-defined entities (UnifaceInstallDir\uniface\misc\umeta.xml).

![Note icon](../images/note_icon.gif)Note: Operations of uugesv08.frm are activated by the UDE during the application generation process.

     * Select Editors ► Form and open the UUGESV08 form component.

     * If you have created new versions of the Uniface defaults, and if the new versions have new names, specify the new names as constants in the component-level Defines trigger.

By default, the names of the Uniface defaults are as outlined in Uniface Defaults for New Model Objects.

For example, create a new version of the defaults for the application model and, instead of the default name U, call it MY. To use these new defaults, enter a constant in the component-level Defines trigger as follows:

#define MODELDEFVERSION = MY

Note that placeholders are defined in the Defines trigger to enable you to specify new versions for the default application model, each of the component types, and for the entities used to produce buttons and menus on presentation components.

Alternatively, you can change the versions of all the Uniface defaults at once by modifying the <DEFVERSION> constant.

     * Compile the UUGESV08 form component. Ensure that the UDE can locate the modified Application Generator. If necessary, modify idf.asn to specify the location of uugesv08.frm.

  4. Compile, test, and use the modified Uniface defaults.