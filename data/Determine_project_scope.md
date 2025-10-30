[📋 Table of Contents](../toc.md)

---

# Determine Migration Project Scope

You must determine the scope of your migration projecthow large it must be to adequately contain the functionality of your existing applications. 

To determine the project scope:

  1. Determine the constraints of the migration project by defining the requirements of the applications after they have been migrated.

One obvious constraint is that the application enables the same functionality as it did before the migration. Other constraints might be: 

     * No new hardware should be required, or only up to a certain cost limit.

     * No new software licenses should be required for operating systems, databases, or other third-party connectivity outside the current maintenance contracts.

     * The user interface must be of a specific type, for example, Web or Windows 8.

     * The migration must be done outside the production environment.

     * The time that the production environment is off-line should be as short as possible.

  2. Audit the current environment, gathering information about the hardware, operating systems, software, networks and other infrastructure. For more information, see [Audit the Current Environment](AuditCurrentEnvironment.md).

  3. Define the new infrastructure for Uniface. 

Review the products supported by Uniface 9 and compare that with your current environment. Also assess the new functionality that you might want to incorporate in your applications.

For every product (or new version of a product), you must determine if and how it can be used in the new infrastructure. Things to think about are:

     * Functionalityis the product capable of performing the job?

     * Licensingis a new license needed?

     * Supportis support available for the specific version of the product?

     * Future plansdoes the product fit in the plans for the future?