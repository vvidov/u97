[📋 Table of Contents](../toc.md)

---

#  CLOSE_FILE

Close the current file that was being used for chunked file transfer. 

CLOSE_FILE()

## Description

Required for chunked files and when no error has been reported by LOAD_FILE_CONTENTS or DUMP_FILE_CONTENTS. 

If errors occur or for single complete file transfers, the file is closed implicitly.