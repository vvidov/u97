[📋 Table of Contents](../toc.md)

---

# Preparing to Install on Unix and Linux

When installing Uniface on Unix platforms, you need to create an environment for each product you intend to install. If the Uniface Router and the Uniface Server are to run under different accounts, the Uniface Router  needs to run under the root account.

  1. Create a user ID for Uniface, for example, user uniface.

  2. Create a home directory for this user. This is where Uniface is installed.

  3. Set up the user environment. 

Make sure that any setup scripts for DBMS, network, or GUI products are executed. Depending on your system, setup scripts might already exist in the global profile for all users. If not, you can put them in the .profile file for the Uniface user account.

Consult your DBMS documentation for information on any quotas that need to be enabled for the Uniface account.

  4. Install the Distributed License Manager (DLM) and configure your license environment. For more information, consult the DLM documentation.

**Related Information**  

[Installing Uniface on Unix and Linux](Perform_a_basic_UNIFACE_install.md "The Uniface installation program and related files are provided in a self-extracting zip file. After extracting the file you can run the Uniface installer.")