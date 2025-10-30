[📋 Table of Contents](../toc.md)

---

# Update Meta Dictionary

Uniface 8 meta dictionary definitions are not compatible with Uniface 9. If you have customized Uniface 8 meta definitions, you will need to re-implement them in Uniface 9. You can choose to have Uniface import the meta dictionary during migration, or do it yourself at a later time.

  * Do nothing. Keep V8 Meta Dictionary definitions until they can be updated manually. 

Choose this option if the Uniface 8 meta definitions were modified and you want to evaluate them before updating to Uniface 9 meta definitions. 

At some point, you will have to import the Uniface meta dictionary file (\misc\umeta.xml) to make any modifications that you require.

![Note icon](../images/note_icon.gif)Note: Failure to upgrade to Uniface 9 definitions can cause problems when deploying the application or copying and converting data.

  * Import the V9 Meta Dictionary, overwriting V8 Meta Dictionary definitions (default)

Choose this option if you want to Uniface to import the Uniface 9 meta dictionary when Uniface 8 meta definitions are detected. This will overwrite the Uniface 8 meta definitions, and any customizations that were made for Uniface 8 will be lost.