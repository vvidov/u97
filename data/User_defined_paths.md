[📋 Table of Contents](../toc.md)

---

# User-Defined Paths

You can use either path-to-path or path-to-connector assignments to define your own paths. For DBMSs with a limited number of logons, you can control the number of open channels by creating a user-defined path to a connector and directing other paths onto the new path. You can also choose to use user-defined paths to improve the readability of your assignment files. 

User-defined path assignments appear in the section [PATHS]. When you define your own path, place that assignment before any other assignment that uses your new path. Your path name must include at least two characters following the initial dollar symbol ($); you cannot use the characters percent sign (%), dollar sign ($), at sign (@), or exclamation mark (!) after the first $ in your path.