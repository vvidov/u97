[📋 Table of Contents](../toc.md)

---

# Specifying Testing Preferences 

  1. Choose Utilities ► Preferences ► Test mode.

For information about the available settings, press F1.

  2. For client/server components, select the environment in which testing will take place. 

You cannot test a non-modal form using Component Editor Test Mode. 

  3. If you choose to start a separate environment for testing client server component, you can specify a command line and configuration files. 

If these are not specified, the starting environment uses the current settings and initializations.

  4. To specify the command line, you can:

     * Enter the command line swtiches and parameters in Command Line on the Test Mode Preferences form. 

     * Select Show Testing Dialog and enter the command line in the prompt form which appears when you start testing.

  5. When specifying a separate runtime environment, specify a startup shell in APS File.

**Related Information**  

[Command Line Switches](Command_line_switches.md "When you start a Uniface application or server, you can optionally supply parameters and qualify the session using command line switches. The switches can be used to compile objects, start a utility, provide information on the location of files, apply operating constraints, and so on. They remain in effect for the duration of that application session.")