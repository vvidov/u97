[📋 Table of Contents](../toc.md)

---

# Compress Component

Determine whether components are compressed during compilation. 

If selected, components are compressed. This is the default.

By default, components are compressed between 25% and 30% of their original size when stored to disk, which can save a great deal of disk space for large applications. The extra time required to decompress a component when it is first loaded at runtime is negligible. Once a component has been decompressed and loaded, it remains in memory until you leave the application. 

To deactivate compression, clear this option. You can also use the /noc command line switch.