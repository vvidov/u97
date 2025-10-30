[📋 Table of Contents](../toc.md)

---

# Connecting to the Source Code Control System

## Before You Begin

Uniface must be configured to use a source code control system. See Configuring Uniface to Use the Source Code System.

If the SCCS system preference Connect at startup is in effect, the Uniface Development Environment automatically connects to the SCCS and opens the default project. 

To connect and disconnect from the SCCS:

  1. Choose Utilities ► Source Code Control.

  2. In the Source Code Control, choose File ► Connect if the SCCS is not connected.

Some SCCSs react by requesting user names, passwords, and so on, whereas others do not react at all. Some systems appear in the task bar, others run hidden. For example:

     * PVCS shows a splash screen.

     * Synergy does not react at all. It can be started earlier with its own startup options, if desired.

After a successful connection, message 6175 is shown:

6175 - Connected to Source Code Control System

  3. Choose File ► Disconnect to disconnect from the SCCS.

When the SCCS is disconnected, the project data is dimmed. 

Most systems do not react at all. Some systems stop while others stay open. In particular, Synergy does not close, there is no visible change in state, and it must be closed by the user.

After successful disconnection, message 6176 is shown:

6176 - Disconnected from Source Code Control System