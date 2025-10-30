[📋 Table of Contents](../toc.md)

---

# Resource Bundle for Mobile Apps

Mobile apps typically have an icon that represents the app on each mobile device and a splash screen that is displayed when it is started. These are platform-specific resources that must be built into the app. The images used for icons and splash screens are delivered as a resource bundle when the mobile app shell is submitted to Buildozer.

![Note icon](../images/note_icon.gif)Note: If you do not provide your own icons or splash screens, the default Uniface icon and splash screen are built into you app. 

The mobile app shell has a Resources Folder property that specifies the directory where the mobile app resources are located. This directory must conform to a defined structure and it must not be \resources directory to which Uniface compiles its output.

![Tip icon](../images/tip_icon.jpg)Tip: If you use the Resource Folder Maintenance tool to specify images, Uniface automatically creates the required directory structure. For more information, see [Prepare a Resource Bundle](preparingResourceBundle.md "To help you prepare a resource bundle with the required directory structure and image files for your mobile app, you can use the Resource Folder Maintenance tool.").

## Resource Folder Structure and File Names

The directory structure required for the mobile resources bundle must contain an imgs directory with \icons and \screens subdirectories. Each subdirectory has platform-specific directories containing image files appropriate to the respective platform. 

Figure 1. Directory Structure for Mobile App Images  
![Directory structure of app resource bundle](../images/appResourcesDir.png)

The names of the files for each platform are pre-defined and must conform to the image requirements of the platform. 

## Android Images

The images for Android icons and splash screens should conform to the names and sizes provided in the following tables.

Table 1. Icons for Android Platforms . 

DPIdots per Inch

Icon |  Size  |  File Name  |  Description   
---|---|---|---  
LDPI |  36x36  |  icon-36-ldpi.png |  Low-DPI devices   
MDPI |  48x48  |  icon-48-mdpi.png  |  Mid-DPI devices   
HDPI |  72x72  |  icon-72-hdpi.png  |  High-DPI devices   
XHDPI |  96x96  |  icon-96-xhdpi.png |  Extra high-DPI devices   
  
For Android splash screens, you can use either resizable NinePatch PNG images (.9.png)or normal PNG files (.png). Android automatically scales the image to the appropriate size for the device. However, for a better user experience, it is recommended that you use a NinePatch graphic from Google. For more information, see < 

Table 2. Splash Screens for Android Platforms . 

Exteither .9.png or .png, depending on the type of graphic.

Splash Screen |  Size  |  File Name  |  Target Device   
---|---|---|---  
Portrait LDPI |  320x426 |  screen-ldpi-portrait.Ext |  Low-DPI devices   
Portrait MDPI |  320x470 |  screen-mdpi-portrait.Ext |  Mid-DPI devices   
Portrait HDPI |  480x640 |  screen-hdpi-portrait.Ext |  High-DPI devices   
Portrait XHDPI |  720x960 |  screen-xhdpi-portrait.Ext |  Extra high-DPI devices   
Lansdscape LDPI |  426x320 |  screen-ldpi-landscape.Ext |  Low-DPI devices   
Lansdscape MDPI |  470x320 |  screen-mdpi-landscape.Ext |  Mid-DPI devices   
Lansdscape HDPI |  640x480  |  screen-hdpi-landscape.Ext |  High-DPI devices   
Lansdscape XHDPI |  960x720 |  screen-xhdpi-landscape.Ext |  Extra high-DPI devices   
  
## iOS Images

The images for iOS icons and splash screens should conform to the names provided in the following tables. These are the names specified by Cordova.

Icons for iOS must comply to specific standards such as a 24-bit depth. For more information, see iOS Human Interface Guidelines: Icon and Image Sizes.

Table 3. Icons for iOS Platforms . 

  * Non-Retina display devices: iPad 2 and iPad mini
  * Retina display devices: iPhone 6s, iPhone 6, and iPhone 5; iPhone 4s; iPad and iPad mini

Icon |  Size  |  File Name  |  Target Devices  
---|---|---|---  
Settings icon  |  29x29  |  icon-29.png |  Non-Retina display devices   
Settings icon 2x  |  58x58  |  icon-29-2x.png |  Retina display devices   
Settings icon 3x  |  87x87 |  icon-29-3x.png |  iPhone 6/6s Plus devices with Retina display  
Spotlight icon  |  40x40  |  icon-40.png |  Non-Retina display devices   
Spotlight icon 2x  |  80x80  |  icon-40-2x.png |  Retina display devices   
Spotlight icon  |  50x50  |  icon-50.png |  Non-Retina iPad device (Spotlight and Settings icon)  
Spotlight icon 2x |  100x100  |  icon-50-2x.png |  Retina iPad device (Spotlight and Settings icon)  
iPhone App  |  57x57  |  icon-57.png |  Non-Retina display devices   
iPhone App 2x  |  114x114  |  icon-57-2x.png |  Retina display devices   
iPhone App |  60x60  |  icon-60.png |  Non-Retina display devices   
iPhone App 2x |  120x120  |  icon-60-2x.png |  Retina display devices   
iPhone App 3x |  180x180 |  icon-60@3x.png |  iPhone 6/6s Plus devices with Retina display  
iPad App |  72x72  |  icon-72.png |  Non-Retina display devices   
iPad App 2x |  144x144  |  icon-72-2x.png |  Retina display devices   
iPad App |  76x76  |  icon-76.png |  Non-Retina display devices   
iPad App 2x |  152x152  |  icon-76-2x.png |  Retina display devices   
  
Table 4. Splash Screens for iOS Platforms  Splash Screen |  Size  |  File Name  |  Description   
---|---|---|---  
Portrait iPhone |  320x480  |  screen-iphone-portrait.png |  Old iPhones without Retina display  
Portrait iPhone 2x |  640x960 |  screen-iphone-portrait-2x.png |  Old iPhones with Retina display  
Portrait iPhone 568h 2x |  640x1136  |  screen-iphone-portrait-568h-2x.png |  iPhone 5/5s with Retina display  
Portrait iPhone 667h 2x |  750x1334  |  screen-iphone-portrait-667h-2x.png |  iPhone 6/6s with Retina display  
Portrait iPhone 736h 2x |  1242x2208  |  screen-iphone-portrait-736h-2x.png |  iPhone 6/6s Plus with Retina display  
Portrait iPad |  768x1024  |  screen-ipad-portrait.png |  iPad without Retina display  
Portrait iPad 2x |  1536x2048  |  screen-ipad-portrait-2x.png |  iPad with Retina display  
Landscape iPhone 667h 2x |  1334x750 |  screen-iphone-landscape-667h-2x.png |  iPhone 6/6s with Retina display  
Landscape iPhone 736h 2x |  2208x1242  |  screen-iphone-landscape-736h-2x.png |  iPhone 6/6s Plus with Retina display  
Landscape iPad |  1024x768  |  screen-ipad-landscape.png |  iPad without Retina display  
Landscape iPad 2x |  2048x1536  |  screen-ipad-landscape-2x.png |  iPad with Retina display  

**Related Information**  

[Prepare a Resource Bundle](preparingResourceBundle.md "To help you prepare a resource bundle with the required directory structure and image files for your mobile app, you can use the Resource Folder Maintenance tool.")