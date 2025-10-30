[📋 Table of Contents](../toc.md)

---

# Analyze the Uniface Application

To analyze the application, it is useful to break down the application structure on the basis of functional areas, shared objects, business rules, and component categories. The goal is to identify all application objects that require changes and the application breakdown areas they participate in.

To analyze the application:

  1. Identify the functional areas in the application. 

You can use functional areas to perform the migration in phases, executing the technical migration one phase at a time. This makes the migration process easier to control. A functional area consists of one or more of the following:

     * Application models

     * Components (Startup Shells, Forms, Services, Reports, Server Pages)

     * Libraries (constants, variables, Procs, include Procs)

     * Variations (menus, glyphs, panels, messages, help texts, etc.)

     * Non-Uniface objects (3GL, stored procedures, OCX objects, etc.)

     * Dependencies to shared objects (templates and all the above)

A functional area can be identified in several ways, for example by using naming conventions. Typically a naming convention is set by the company as a standard practice. You can use naming conventions to identify functional areas only if:

     * The convention is enforced and reliable.

It is essential to know whether the used naming convention is enforced and reliable, or whether it is only considered good practice. A naming convention that is not reliably enforced results in higher risk factors.

     * The meaning of the codes used in the naming convention is clear.

Naming conventions often describe the functional area of an object, the role the object plays in the functional area, a functional description of an object and a sequence number. Often, the various parts in the name of the object have either a fixed length (a code) or area separated by a separator character such as an underscore.

In a typical application design, there is usually one functional area per application model. If a naming convention is not being used, application models can be used as a starting point to determine functional areas. Or, if the application uses multiple entry-points, startup shells could be used as a starting point to determine functional areas.

  2. Gather the information about each functional area, including a description of the area and an indication of its reliablity.

  3. Determine the dependencies between functional areas.

It is essential to determine how self-contained a particular functional area is. For an area that is not self-contained, you must identify dependencies to determine the order of the technical migration.

  4. Indentify shared objects in the application.

The shared objects are the foundation of the application. Many of the objects in the application have dependencies on shared objects. It helps to know the shared objects and what their scope is in the application. Every object in Uniface can be a shared object, for example: 

     * A startup shell can be the main entry point to the application, so it is used by every functional area in the application

     * An application model can contain all definitions for control and navigation fields (for example, buttons) used by components or component templates

     * Templates (component, entity, field layout, field syntax, and field interface) are probably always shared objects and contain the default code and definitions used by other objects

Only objects that are shared over multiple functional areas are considered to be shared objects. These need to be migrated and tested first.

  5. Identify the business rules in the application.

Business rules can exist in various specific places in the application, or they can be spread around everywhere in the application. Often they are kept in places where they are part of a specific object, so they can be reused as much as possible. Typical places are the application model, templates, services, hidden forms, global Proc, and included Proc.

  6. Identify component roles in the application.

The components in the application do the actual work at runtime. Often, you can categorize the components by the roles used to implement the functionality. Typical roles include:

     * Maintenance forms

     * Property forms

     * Index forms

     * Pick list or select forms

     * Menu or hotspot forms

     * Controller components

     * Service components

     * Data access components