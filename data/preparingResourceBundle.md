[📋 Table of Contents](../toc.md)

---

# Prepare a Resource Bundle

To help you prepare a resource bundle with the required directory structure and image files for your mobile app, you can use the Resource Folder Maintenance tool.

## Before You Begin

Using your preferred graphic tools, create images of the correct size and type. For iOS, they should be PNG files. For Android, they can be PNG (.png) or NinePatch PNG files (.9.png). The image files can have any name but the extension must indicate the type of graphic. Uniface will copy them to the correct name in the resource bundle. 

![Note icon](../images/note_icon.gif)Note: If you do not provide your own icons or splash screens, the default Uniface icon and splash screen are used. 

The Resource Folder Maintenance tool helps you to identify the images you need, and add and organize them into the required directory structure. For more information, see Resource Bundle for Mobile Apps.

  1. When editing the startup shell for the mobile app, go to the Local tab. 

  2. Click the >> button beside the Resources Folder field to open the Resource Folder Maintenance tool.

The tool lists the images that must be included in the bundle for each platform, and their size. 

  3. Enter or select the resource folder. 

If the required directory structure does not exist, Uniface creates it. If the required subdirectories are already available, Uniface scans them for the required image files.

     * If the image is not available, the thumbnail shows a folder icon:  ![Add to Folder icon](../images/AddToFolderIcon.png)

     * Otherwise, the actual image is displayed.

![Note icon](../images/note_icon.gif)Note: If both .png and .9.png files with the same name are present in the folder (which can only happen if you manually add files), the .9.png file is displayed. 

  4. To add an image to the resource folder: 

     1. Click the name of the icon or splash screen you want to add. 

     2. In the resulting dialog, select the PNG image to use for the icon or splash screen.

Uniface copies the image to the resource directory using the correct file name. The thumbnail of the image should now be displayed. You can hover over the image to display it at a larger size.

![Note icon](../images/note_icon.gif)Note: Uniface does not verify the image size nor convert it to the correct size. However, the name and size will be checked during the build process on Buildozer. 

![Resource Folder Maintenance tool showing newly added image.](../images/ResourceFolderMaintenance_hover.png)
  5. Repeat this for all the images required for your selected platforms.

During the build process, the resource bundle is compressed into a ResourceBundle.zip file and submitted to the build service with the startup shell definition.

**Related Information**  

Resource Bundle for Mobile Apps