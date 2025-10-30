[📋 Table of Contents](../toc.md)

---

# Maintain and Tune RMS Indexed Files

You can optimize an existing file in one of several ways: 

  * Through creating an optimal internal file structure

  * Through cleaning up the file

  * Through making the file contiguous

For a full description on maintaining and tuning RMS indexed files, see your RMS documentation.

The recommended procedure is: 

  1. Expose the files to their normal usage, so that valid statistics can be gathered.

  2. Create an optimal file structure. See [Create an Optimal Internal File Structure](Create_an_optimal_internal_file_structure.md "You can create an optimal internal file structure interactively or non-interactively.")

This procedure should be repeated periodically when use of the file changes; that is, after the addition or removal of a significant number of records.

  3. Once the file has an optimal structure, clean it up at regular intervals. See [Clean Up the File](Clean_up_the_file.md).

  4. For extra performance, you can decide to make the file contiguous.