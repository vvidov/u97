[📋 Table of Contents](../toc.md)

---

# Upgrading From a Previous Release of Uniface 9

Existing users of Uniface products can upgrade to the current release if they are using a previous release (such as 9.6) of the same version (Uniface 9). 

If you want to upgrade an existing installation of Uniface, you need to be aware of the following: 

  * As of 9.7.01, Uniface Flow is no longer delivered, so the Workflow workspace, Process Studio, and test environment have been removed from the Uniface Development Environment. If you need to maintain Uniface Flow applications, you should continue to use the Uniface 9.6 Development Environment. 

  * As of 9.7.01, the default implementation of many widgets for dynamic server pages has changed from Dojo JavaScript widgets to HTML 5 controls. Depending on the browser, the HTML controls differ slightly in behavior and appearance from the JavaScript controls. 

  * As of 9.6.05, SQLite is the default Repository database. If you previously used solidDB, you can continue to do so but it is not included with the installation media.

## Upgrading an Existing Installation

To upgrade an existing installation, you need to install Uniface using the default database, and then configure Uniface to use your existing (version 9) Repository and environment. It is not possible to install Uniface over an existing installation if it included Uniface Flow.