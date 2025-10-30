[📋 Table of Contents](../toc.md)

---

# parallel transaction

A transaction that exists simultaneously with, and completely independently of, another transaction in the same application session.

Committing or rolling back one transaction does not affect the other. In an environment using non-modal forms, parallel transactions are often necessary to maintain data integrity in simultaneous form sessions.

**Related Information**  

transaction

[non-modal form](nonmodal_form.md "A form that can get and lose focus without being exited \(that is, while continuing to be displayed\).")