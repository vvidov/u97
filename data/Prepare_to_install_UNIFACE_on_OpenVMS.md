[📋 Table of Contents](../toc.md)

---

# Preparing to Install on OpenVMS

The tasks that need to be performed depend on your platform, databases, and preferences. At the very least you should do the following.

  1. Create a user ID for Unifacefor example, user uniface.

  2. Create a home directory for this user. This is where Uniface is installed.

  3. Set up the user environment. Make sure that any setup scripts for DBMS, network, or GUI products are executed.

Depending on your system, setup scripts might already exist in the global login for all users. If not, you can put them in the login.com file for the Uniface user account.

Consult your DBMS documentation for information about any quotas that need to be enabled for the Uniface account.

  4. Install the Distributed License Manager (DLM) and configure your license environment.

**Related Information**  

[Installing Uniface on OpenVMS](Perform_basic_installation_on_OpenVMS.md "The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.")