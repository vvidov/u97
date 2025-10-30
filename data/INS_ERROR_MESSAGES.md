[📋 Table of Contents](../toc.md)

---

# Ingres Error Messages

By default, Ingres returns generic error codes to $dberror. Ingres can also return local error codes. To return local error codes to $dberror, set the II_EMBED_SET Ingres variable as follows: 

    II_EMBED_SET = DBMSERROR

If you need to return generic error codes and Ingres is set up to return local error codes, set the II_EMBED_SET Ingres variable as follows: 

    II_EMBED_SET = GENERICERROR

For information about Ingres errors returned in $dberror and the II_EMBED_SET Ingres variable, refer to your Ingres documentation.