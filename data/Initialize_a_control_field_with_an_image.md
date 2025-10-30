[📋 Table of Contents](../toc.md)

---

# Images as Initial Values in Control Fields

An image can be loaded as an initial value in a control field such as a command button.

An ideal definition for such a field is to specify it to be a Control field, with an Initial value set to ^GlyphName or @FileName.

This is a declarative definition that causes Uniface to: 

  * Load the data into the field

  * Keep the data if the surrounding data is cleared

  * Apply $language and $variation to the retrieved value, if the data comes from UOBJ.