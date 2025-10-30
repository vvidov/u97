[📋 Table of Contents](../toc.md)

---

# Creating and Removing Links in Server Pages

To create a link within the same server page, for example, a link that the user can use to jump from one section to another, you must create an anchor (target location), and then create a link that points to the anchor. Anchors are also called named anchors.

If the target location is a heading, you can directly link to it without creating an anchor.

  1. Create an anchor:

     1. Move the cursor to the beginning of a line where you want to create an anchor, or select some text.

     2. From the main menu, choose Insert  ► Named Anchor.

     3. In the Named Anchor Properties dialog, type a unique name for the anchor in the Anchor Name field (up to 30 characters). 

If you include spaces, they will be converted to underscores ( _ ). If you selected some text, this box already contains a name.

     4. Click OK.

An anchor icon appears in the server page to mark the anchor's location.

  2. Create a link to the anchor:

     1. Move the cursor to the place where you want to create a link, or select the text or image that you want to link to the anchor.

     2. From the main menu, choose Insert  ► Link.

     3. In the Link Properties dialog box, define the link properties:

Properties |  Description  
---|---  
Link text |  If you've already selected an image or text before clicking the Link button, the selected text or the image file name will be entered here. Otherwise, you must enter the text that you want to use as the link.  
Link Location |  Type the local path and filename or remote URL of the page you want to link to. If you're not sure of the path and filename for a local file, click Choose File to look for it on your hard disk or network. For remote URLs, you can copy the URL from the browser location field.  To link within the same server page, select a named anchor or a heading in the current server page from the drop-down list.  
  
  3. To remove a link:

     1. Select the linked text or the linked image.

     2. Open the Format menu and choose Remove Links.

     3. From the main menu, choose Format  ► Remove Links.

  4. To discontinue a link, so that text you type after the link is not included as part of the link, move the cursor to the point where you want the link to end, and from the main menu, choose Format  ► Discontinue Link.