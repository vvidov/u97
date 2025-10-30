[📋 Table of Contents](../toc.md)

---

# Testing DSPs on Mobile Devices

During development you can test the user interface on mobile devices by scanning a QR code for the URL of the dynamic server page.

  1. Ensure that your development web server is accessible to the mobile device, for example via a WiFi network. 

  2. Change the URL used to test DSPs to the correct server address and not just localhost. Choose Utilities ► Preferences ► Test Mode and edit the Test URL.

By default, Test URL is set to something like  You can specify a network address () or an IP number ().

  3. Generate a QR code for the main DSP of your mobile app. You can do any of the following:

     * Open the DSP and choose File ► Show QR Code .

     * Press `[Ctrl+F3]`

     * Right-click the shortcut of a DSP and choose Show QR Code.

Figure 1. QR Code  
![QR code generated for a DSP](../images/QRCode.png)

![Tip icon](../images/tip_icon.jpg)Tip: You can edit the URL to generate a new QR code. This makes it easy to load a different component or change the network address.

  4. Scan the QR code with your phone or tablet to run the server page in your device's web browser.

Alternatively, you can click the QR code to open it in a browser on your desktop machine, or press `[Ctrl+D]`.

**Related Information**  

Testing DSPs in the Uniface Previewer App