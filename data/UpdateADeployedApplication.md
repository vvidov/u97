[📋 Table of Contents](../toc.md)

---

# Update a Deployed Application

You can deploy a new version of an application, or just a updated set of objects, without shutting down the Uniface Router and application servers. 

This is only possible if the following conditions are met: 

  * All Uniface Servers are guaranteed to end within a few days, either because clients use exclusive servers, or shared services are started with /maxreq or /maxidle to ensure that they will end.

  * Client applications are regularly restarted, for example, if they are normally started in the morning and closed in the evening. The client application must be restarted for it to pick up the updates.

  * The upgraded objects do not include signatures changes for components on the server that are activated by remote clients.

![Note icon](../images/note_icon.gif)Note: If a client uses more than one Uniface Server, it is possible that one client has access to old versions of the components and another uses the new version. This is usually undesirable. 

  1. Package the application or object in one or more UAR files.

  2. Edit the assignment files of the application or Uniface Server to add the location of the new UAR files to the [[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") section.

For example, if the updated application objects are in myapp.updates_20081205.uar, add this file as the first entry under [RESOURCES] in the myapp.asn file:
         
         ;myapp.asn
         [SETTINGS]
         $SEARCH_RESOURCES = resources_only
         
         [RESOURCES]
         c:\myapp\myappUpdate1.uar
         c:\myapp\myappMain.uar
         c:\myapp\usys.uar
         c:\myapp\usys@usa.uar
         c:\myapp\usysicon.uar

If objects are not found in the first .uar, Uniface looks in the next .uar and so on until it finds it. So objects that were not updated can still be located.

Uniface applications and servers that are already running continue to use the existing .uar, but newly-started ones use the updated application. For client/server applications, this allows clients to be gradually moved to the updated application. 

  3. When no Uniface servers remain that use the old .uar file, and the file is no longer required, you can delete it from the [RESOURCES] section.

  4. To revert to the old version, remove the new .uar file locations from the assignment file.