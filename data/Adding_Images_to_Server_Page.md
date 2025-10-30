[📋 Table of Contents](../toc.md)

---

# Adding Images to a Server Page

You can insert GIF, JPEG, BMP, and PNG images into your server page. You can also use them to create links. Once you have inserted an image into your server page, you can edit its properties such as the height, width, spacing, and text alignment.

  1. To insert an image into a server page:

     1. Move the cursor to the point where you want the image to appear.

     2. From the main menu, choose Insert ► Image. 

The Image Properties dialog box appears.

     3. Type the location and filename of the image file, or click Choose File to search for an image file on your hard drive or network.

It is best to link an image using the relative path. For example, in the Uniface's default web configuration, some image files, such as warning.gif, are located in the directory UnifaceInstallDir\uniface\webapps\uniface\common\images\. In the Image Location field, type in ../../images/uwindow\warning.gif instead of the absolute path.

To view the image in the Uniface Development Environment, set the test URL and start the Web server. See Configuring the Web Test Environment.

     4. In the Alternate text field, type a simple description of your image as the alternate text that will appear in text-only browsers (as well as other browsers) when an image is loading or when image loading is disabled.

Alternatively, you can select Don't use alternate text.

     5. If needed, click other tabs so you can adjust the settings such as alignment in the Image Properties dialog box.

  2. To edit image properties, double click the image to display the Image Properties dialog box. Click the appropriate tab to edit the applicable properties.

Tab |  Property |  Description  
---|---|---  
Location |  |  edit image location, tooltip and alternate text  
Dimensions |  Actual Size |  Select this option to undo any changes you've made to the dimensions and return the image to its original size.  
Custom Size |  Select this option and specify the new height and width, in pixels or as a percentage. This setting does not affect the original image file, just the image inserted in your page.  
Constrain |  If you change the image size, it is a good idea to select this in order to maintain the image's aspect ratio so that it does not appear distorted. If you choose this option, then you only need to change the height or width, but not both.  
Appearance |  Spacing |  Specify the amount of space surrounding the image; between the image and adjoining text. You can also put a solid black border around the image and specify its width in pixels. Specify zero for no border.  
Align Text to Image |  If you've placed your image next to any text, select an alignment icon to indicate how you want text positioned relative to the image.  
Image Map |  Click Remove to remove any image map settings.  
Link |  Enter a Web page location |  If you want to define a link for this image, enter the URL of a remote or local page, or select a named anchor or heading from the drop-down list. Click Choose File to search for an image file on your hard drive or network.  
Show border around linked image |  If checked, displays the link highlight color around the image.  
  
  3. Click OK to confirm your changes.