[📋 Table of Contents](../toc.md)

---

# Configure Uniface Router Recovery on Unix

If the Uniface Router fails for some reason, it is automatically restarted. 

To configure Uniface Router recovery on Unix

  1. Run insunis to define Unifaces environment variables.

  2. Start urouter as a batch process by running urouter.sh.

By default, if the Uniface Router fails, it is restarted after 10 seconds. To stop the Uniface Router completely, stop the urouter.sh script process.

  3. If you want to change the crash behavior, edit the urouter.sh.

**Related Information**  

insunis