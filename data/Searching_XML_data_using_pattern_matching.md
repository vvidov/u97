[📋 Table of Contents](../toc.md)

---

# Search XML Export Files

XML files are structured documents that are suited to searches, particularly those using pattern-matching techniques. Both structural and textual patterns can be used as the basis of a search. Structural patterns can be found by searching with logical operators, such as AND, OR, and NOT. Textual patterns can be found using wildcards. These techniques can be combined to create powerful search techniques.

![Caution icon](../images/caution_icon.jpg)Caution:

Search and replace operations are an extension of search operations. They are an advanced and powerful technique that, if conducted incorrectly, can corrupt your Repository. Changes made to export files outside of the Uniface Development Environment are not supported by Uniface.

  * To search for text strings, search for components that have text that matches a wildcard string, such as #include *crypt.

This search finds all components including the Proc modules myencrpyt and mydecrypt. Many XML editors and search tools support wildcards in search profiles. For more information, see the documentation for your search tool.

  * To search multiple files:, use an operating system utility such as the Microsoft Windows Find Files utility.

For example: 

    1. In Microsoft Windows NT, select Start ► Find ► Files or Folders.

    2. Click _Browse_ to navigate to your XML export files.

    3. Enter *.* in the _Named_ field, and

    4. Enter your search string in the _Containing Text:_ field.

Entering <DESC would find all XML export files in the directory, regardless of their file extension.

  * To search for a pattern: 

    1. Export a group of similar application objects.

For example, a developer exports a group of Uniface Server Pages by exporting one component and then appending several more Server Pages.

    2. Using an appropriate search tool, construct a search based on the pattern required

For example, the following search profile:
           
           Find in: <UFORM>
           All: <OCCURRENCE> Elements
           Containing Content: OldStyle.css
           And
           Containing Content: #include *
           Or
           Containing Content: call MyProc

![Note icon](../images/note_icon.gif)Note: To improve performance on searches of large data files, place the most restrictive search criterion first.