[📋 Table of Contents](../toc.md)

---

# USEC_USERPASSINFO

Provide authentication information

## Return Values

  * USEC_SUCCESSauthentication successful, no info returned 

  * USEC_INFOauthentication successful, info returned in Error members 

  * USEC_ERRORauthentication failed, error returned in Error members 

## Description

Provide authentication information, such as Your password will expire in x days, and so forth. The username is a null-terminated string in Username. The password is a null-terminated string in Passwd.