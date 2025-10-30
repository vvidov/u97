[📋 Table of Contents](../toc.md)

---

# Install Over an Existing Installation

Although it is possible to install Uniface over an older installation, it is not recommended except in unusual circumstances. 

Instead, you should install in a different library or remove the old installation first.

However, it might sometimes be necessary to install on top of a previous installation of the same version, for example, when an object has been accidentally removed or has become corrupted.

  1. Stop all Uniface processes (such as the UROUTER), including the subsystem itself (if created).

  2. Run the installer. 

When you install on top of a previous installation, the following occurs: 

     * The subsystem, class, job queue, and job description are all recreated, replacing the old ones if they have the same name. If the names differ, then the old ones will remain.

     * Existing assignment files are moved to file BAK before new ones are generated.

  3. When the installer has finished, use DSPJOBLOG to check the job log for any error messages.