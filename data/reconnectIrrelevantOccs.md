[📋 Table of Contents](../toc.md)

---

# Reconnect Process for Irrelevant Occurrences

## No Database Connection

Uniface does the following for all disconnected occurrences without a modification status and a connection to the database:

  1. Uniface searches for the occurrence in the component using the disconnected occurrence Id.

  2. If the occurrence exists in the component, the reconnect process continues at step 4.

  3. If the occurrence does not exist in the component, Uniface recreates the occurrence using the same disconnected occurrence Id.

  4. Field data is copied from the disconnected occurrence.

  5. Occurrence modification flags are set to New ($occmod=1, $storetype=1).

  6. Field modification flags are set to Modified ($fieldmod=1).

  7. The disconnected occurrence is deleted, and the retrieve/reconnect process continues with the next disconnected occurrence.

## With Database Connection

Uniface does the following for all disconnected occurrences without a modification status, but with a connection to the database:

  1. Uniface searches for the occurrence in the component using the disconnected occurrence Id.

  2. If the occurrence exists in the component, the reconnect process continues at step 6.

  3. If the occurrence does not exist in the component, Uniface searches for the disconnect occurrence in the database using the primary key. The read trigger is fired.

![Caution icon](../images/caution_icon.jpg)Caution:

Incorrect Proc code in the Read trigger might cause Uniface to fail while retrieving the occurrence from the database, resulting in unexpected behavior of the reconnect process.

  4. If the occurrence exists in the database, it is loaded into the component. The reconnect process continues at step 6.

  5. If the occurrence does not exist in the database, it is treated as a new and is created using the disconnected occurrence Id.

  6. Field data is copied from the disconnected occurrence.

  7. Occurrence modification flags are set to New ($occmod=1, $storetype=1).

  8. Field modification flags are set to Modified ($fieldmod=1).

  9. The disconnected occurrence is deleted, and the retrieve/reconnect process continues with the next disconnected occurrence.

![Note icon](../images/note_icon.gif)Note: After the reconnect process, key validation should be used to check for duplicate keys in the database.