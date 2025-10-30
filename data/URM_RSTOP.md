[📋 Table of Contents](../toc.md)

---

# Stop URouter

Stop the Uniface Router in normal or forced mode. All new connection requests are refused and no new servers will be started. 

This form can be accessed only by privileged users.

## Fields

  * Mode

Forcedall servers are stopped immediately, clients are disconnected, and the Uniface Router exits.

Normalexisting clients are allowed to deliver requests to servers until the server reports that it has no locks and no context (active component instances). At that moment the server is stopped. Once all the servers are stopped, the remaining clients are disconnected and the Uniface Router exits.

  * Messagemessage displayed to new clients or monitors that are refused connection. 

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")

[Uniface Router Monitor](UNIFACE_Router_Monitor.md)