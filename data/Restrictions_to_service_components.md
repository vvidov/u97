[📋 Table of Contents](../toc.md)

---

# Restrictions on Proc for Services

Because service components do not allow user interaction, you cannot use Proc statements that display data or expect data data input.

Tthe following Proc statements should not be used in services: 

  * askmess

  * apexit

  * display

  * edit

  * help

  * print

  * run