[📋 Table of Contents](../toc.md)

---

# Create an Optimal Internal File Structure

You can create an optimal internal file structure interactively or non-interactively. 

Unless you have an exact knowledge of the internal RMS file structures and how they affect the performance of files, it is recommended that you use the non-interactive method as briefly described here: 

  1. Create an analysis of the file with the command:
         
         $ ANALYZE/RMS/FDL my_file.rms

This creates a file called my_file.fdl which contains information about the internal structure of the file and its use.

  2. Create a new analysis file which describes the optimal file structure:
         
         $ EDIT/FDL/ANALYZE=my_file.fdl/NOINTERACTIVE my_new_file.fdl

  3. Create your new optimal file:
         
         $ CONVERT/FDL=my_new_file.fdl my_file.rms my_new_file.rms