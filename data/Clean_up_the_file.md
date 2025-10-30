[📋 Table of Contents](../toc.md)

---

# Clean Up the File

A file can have an optimal structure but can also be internally fragmented, that is, it can contain many deleted records, or have a large number of internal area extents. 

  1. Reclaim the space occupied by deleted records. Use the command:
         
         $ CONVERT/RECLAIM my_file.rms

  2. Clean up the file. Use the command:
         
         $ CONVERT my_file.rms my_new_file.rms

  3. If you have the available contiguous disk space, you can make the file contiguous with the command:
         
         $ COPY my_file.rms my_new_file.rms /CONTIGUOUS

This reduces the number of physical disk I/Os required to read a record, as there is more chance of the required data being in memory.

In the example above, the names my_file and my_new_file are intended to clearly indicate which is the original file and which is the new one. The same file name can be used, in which case the new files simply have a higher version number.

This command reclaims space occupied by deleted records more effectively than the first command because it also removes buckets that were filled with deleted records. Bucket splits and record reference vectors disappear because the new file is a clean copy.