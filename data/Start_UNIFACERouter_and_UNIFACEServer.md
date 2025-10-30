[📋 Table of Contents](../toc.md)

---

# Starting the Uniface Router on OpenVMS

To access a database, file, or Uniface component on OpenVMS, the Uniface Router needs to to be running. You can start the Uniface Router manually or submit it as a batch job.

  * Enter the following on the command line to start a Uniface Router on TCP port 12345:
        
        set def device-name:[InstallDir]
        @[.adm]insunis
        urouter tcp:+12345

  * To submit the Uniface Router with a batch job:

    1. Create a DCL script, for example, urouter_batch.com:
           
           $ set def Disk:[InstallationDirectory]
           @[-.adm]insunis
           urouter URouterArguments

    2. Submit this script to a batch queue as follows:
           
           submit /noprinter/notify Disk:[ScriptDirectory]urouter_batch.com

If this command does not return an error, the Uniface Router started successfully, or the job is still waiting. 

Use show queue to see if your job is executing or waiting. See the OpenVMS documentation or online help for more information about the submit command.

## What to Do Next

To connect the client to the Uniface Router, see [Registering Clients with the Uniface Router](Register_a_client_with_the_UNIFACE_Router.md "For a Uniface client application to receive messages from another Uniface application \(client or server\), it needs to be registered with the Uniface Router. You can register a client application from the command line, in the client assignment file, or in Proc.")

**Related Information**  

Uniface Router Processing on OpenVMS

Uniface Router