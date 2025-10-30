[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Web Development

Uniface 9 introduces greatly enhanced Web development, which results in many changes in the way Uniface supports and stores Web application definitions.

The major changes are the following:

  * Server page layout information is incorporated into the server page itself rather than in an external skeleton file. The complete definition of a server page is stored in the Repository and compiled into .usp files. 

  * The new Server Page Editor incorporates an integrated graphical HTML layout editor, the Server Page Layout Editor, which is the main tool for defining server pages. The Component Editor is used to view the data structure, load fields, define properties, and write Proc code in triggers. 

  * Skeleton files (.hts) are no longer required, but they are still supported at runtime. You can use the $SEARCH_SKELETON assignment setting to designate the search order for the source of Web layout information. The default is to use the .usp file. For more information, see [$SEARCH_SKELETON](SEARCH_SKELETON.md "Specify the order of searching for layout definitions of server pages.")..

  * HTML hooks are no longer required. Instead the Uniface XHTML tags can be inserted directly into the server page layout.

  * It is now possible to load fields into an empty server page entity using Free Format and Tabular layout, as well as Vertical layouts.

Complete documentation about Web development and deployment using Uniface is available  in the collection Developing Web Applications.  The tutorial [Tutorial: Developing a Web Application with Static Server Pages](tutorialWebUsp_Intro.md "In this tutorial, you build a web application using static server pages. The application allows you to create, retrieve, and update sales orders and their order lines in a web environment.") can help you get started.

## Skeleton Files

Uniface 9 integrates Web page layout information into the structure of server pages and stores this layout information in the Repository, whereas Uniface 8 used HTML skeleton files (.hts). Uniface 9 server page layouts are available at compile time and can be edited using the integrated HTML editor, which appears when you open a server page component.

In Uniface 8, HTML skeletons are explicit and separate from their corresponding Uniface 8 server pages. A Uniface 8 HTML skeleton is combined with its server page only at run time, so you cannot see what your server page will look like until you have built and modified the skeleton file and tested the server page.

The Migrate Repository Utility offers several options for migrating Uniface 8 server pages, with or without corresponding skeleton files. For more information, see Migrate Repository Utility..

A server page can contain only one HTML structure. If multiple HTML structures are required to generate the HTML output for one server page, you need to use external .hts files. However, Uniface 9 does not automatically synchronize external skeleton files (.hts) with a server page. 

## Server Page Editor and Layout Editor

Server page layout information is maintained by the enhanced Server Page Editor using an integrated graphical HTML layout editor. The Server Page Layout Editor replaces the Paint Tableau used in previous Uniface versions. It is used to define the layout, including the embedded data structure and other HTML-based definitions, by inserting text, images, links, tables, and so on. The layout editor also supports more advanced features such as Java scripting and style sheets. 

For more information, see [Server Page Editor](Server_Page_Editor_1.md "The Server Page Editor enables you to create the user interface of Uniface Web applications. It consists of the Component Editor and an integrated web page editor.") and [Server Page Layout Editor](Server_Page_Layout_Editor_1.md "The Server Page Layout Editor is an integrated Web page editor that enables you to define the layout of server pages. It has its own menu bar, toolbars, views, and much other functionality, and supports binding and navigating to Uniface component entities and fields.")..

Because of the enhanced Uniface 9 functionality, the Component Editor Preferences form no longer has the options Generate HTML and HTML Editor. 

## Uniface XHTML tags

In Uniface 8, HTML hooks were used to insert Uniface-specific HTML tags into the HTML structure. in Uniface 9, you can insert these tags directly into the layout from the Insert menu of the Server Page Layout Editor.

  * <x-entity>defines component entities 

  * <x-occurrence>defines multiple occurrences 

  * <x-subst>defines Web-specific fields and label representations. It can also be used to insert a limited set of Uniface functions and JavaScript files

For more information, see Uniface XHTML Elements for Static Server Pages and [Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")..

## Server Page Data Structure

![Note icon](../images/note_icon.gif)Note: Uniface 9.4 introduced a different mechanism for synchronizing the component data structure and layout. Synchronization is no longer automatic.

The entity and field elements in the HTML structure control the components data structure. The component's data structure determines the entity relationships and order of field processing. It can be viewed in the Component Editor and is automatically regenerated at any significant Component Editor action, such as store, compile, exit, and so on. The data structure can also be manually regenerated using the Refresh Structure option in the toolbar or View menu. Objects in the data and HTML structure are synchronized based on the object name. Any duplicates can result in unpredictable behavior.

It is possible to define the data structure only in the Server Page Layout Editor, not in the Component Editor. In Uniface 8, because you could modify the .hts file, it was possible that the component's data structure could differ from the HTML structure, which can cause undesirable behavior in Uniface 9. For more information, see [Migrating to Uniface 9](MigrateFromUniface8toUniface9.md "Uniface provides a customizable utility for migrating the Repository from Uniface 8 to 9.")..

**Related Information**  

Uniface 9.5: Uniface RIA Enhancements

Uniface 9.4: Web Development Enhancements