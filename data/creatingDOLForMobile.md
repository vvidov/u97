[📋 Table of Contents](../toc.md)

---

# Creating DOL Files for Windows CE Applications

If you are deploying a CE mobile application using the classic approach, you need to ensure that the uobj.dol does not include the glyphs that are included in a normal DOL file.

The usys.dol file that is installed with Uniface on a Windows Mobile device contains no glyphs, so it is smaller than the usys.dol file on the development system. 

However, when you generate a uobj.dol (including menus and panels) to be put on your Windows Mobile device, it includes the entire usys.dol from your development system, including the glyphs. This DOL may be too large for the mobile device.

  1. Generate the uobj.dol by starting Uniface with the /dol command line switch.

/dol

  2. Using the Resource Manager (urm) or another zip utility, delete all files with the .gly extension that are not required by your application from the uobj.dol file.

## What to Do Next

You can now move the generated uobj.dol to your device.

**Related Information**  

DOL Files

/dol

urm