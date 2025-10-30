[📋 Table of Contents](../toc.md)

---

# [ENTITIES]

Settings in the [ENTITIES] assignment file section direct individual entities to a path, give the target database table a different name than the name of the entity, or specify the physical file name for database tables for record-level databases.

Entity-to-path assignment, where the path leads to a network connector:

Entity.ApplicationModel {=} $PathToNetwork:Entity.ApplicationModel

Entity-to-path assignment, where the path leads to a database connector:

Entity.ApplicationModel {=} $PathToDatabase:Table.*

Entity-to-path assignment, where the path leads to a record-level database connector:

Entity.ApplicationModel {=} FileName.*

## Arguments

  * Entity is the logical entity name used by Uniface. Wildcards are allowed in Entity.

  * ApplicationModel is the logical application model name used by Uniface. Wildcards are allowed in ApplicationModel.

  * $PathToNetwork is the name of a path that leads to a network connector.

  * $PathToDatabase is the name of a path that leads to a field-level database connector.

  * Table is the table name used by the database. For every wildcard in Entity and/or ApplicationModel, a corresponding wildcard in Table must be provided.

  * FileName is the physical file name (including path) of the table for record-level databases. For every wildcard in Entity and/or ApplicationModel, a corresponding wildcard in FileName must be provided.

The following example assignment file redirects entities, based on the name of the application model, to different network paths:

    [ENTITIES]
    *.model1 = $tcp1:*.model1
    *.model2 = $tcp2:*.model2

The following example assignment file redirects entities, based on the name of the application model, to different tables in the database:

    [ENTITIES]
    *.model1 = $sol:model1_*.*
    *.model2 = $sol:model2_*.*

The following example assignment file redirects entities, based on the name of the application model, to tables of a record-level database that are stored in different directories:

    [ENTITIES]
    *.model1 = seqdatabase\model1\*.*
    *.model2 = seqdatabase\model2\*.*

**Related Information**  

[Entity-to-Path Assignments](Entity_to_path_assignments.md "Entity-to-path assignments are used to provide and additional or alternative names or paths for entities.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")