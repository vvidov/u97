[📋 Table of Contents](../toc.md)

---

# hitlist

A temporary list of the primary key or physical record address of every occurrence of an entity in a database that matches a retrieve profile (each occurrence is one hit), but which has not yet been fetched from the database.

Using the information in the hitlist, Uniface fetches the actual occurrences from the database when they are needed (for example, to display on a form). The hitlist mechanism saves database I/O and memory use. Uniface builds stepped hitlists in which the list comprises a previously defined number of occurrences (the default size is ten hits) if the underlying DBMS supports this.

**Related Information**  

list

primary key

occurrence

[entity](entity.md "An element in the model or a component that represents data. It usually represents a table in a database.")

retrieve profile

[form](form.md "A locally-run Uniface component that provides a user interface to the application. Forms can be used to view and update the database. They can produce printed output and access global objects.")

select cache