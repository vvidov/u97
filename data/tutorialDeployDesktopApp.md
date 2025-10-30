[📋 Table of Contents](../toc.md)

---

# Deploy the Application

In this tutorial, we create a Uniface deployment archive and a desktop shortcut to start the application. 

  1. From the Start Page, choose Go To ► Administration ► Deployment Archive.

The Define Deployment Archive form is displayed,, which is used to select and package objects into a Uniface archive file (UAR) for deployment. 

  2. Add the startup shell, component, and signatures to the archive.

     1. In the Selection Scope field, select Startup Shells, then click the Add button.

     2. Select the SALES_APP shell, click Add to Archive, and then click Close.

     3. Change the Selection Scope to Forms. 

     4. Select the SALES_ORDER form, click Add to Archive, and then click Close.

![Add SALES_ORDER form to UAR](../images/addFormToUar.png)

     5. Select Include Signatures for Uniface components to add the component and entity signatures.

     6. Optionally add text for the application readme file.

The green check marks beside the selected objects indicates they have been successfully compiled.

![Objects added to the UAR definition](../images/deployArchiveForm.png)

  3. To generate the archive file, click Archive, and in the confirmation message, click Create.

The sales.uar file is created in your Uniface \project directory. You can open it with a zip utility to examine the contents.

  4. Create an assignment file sales_app.asn with the following contents:
         
         #file <UnifaceInstallDir>\common\adm\dbms.asn ![Reference to callout number 1](../images/zzCallout1.png)
         
         [SETTINGS]
         $enhanced_edit          all
         $putmess_logfile        <UnifaceInstallDir>\log\sales_app.log
         
         [RESOURCES]
         <UnifaceDataDir>\project\sales_app.uar ![Reference to callout number 2](../images/zzCallout2.png)

![Callout number 1](../images/zzCallout1.png)|  The dbms.asn file determines path and database used for your application data. By default, this is an SQLLite database called userdata.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The [RESOURCES] section specifies the locations where Uniface look for your application resources. In this case, they are all in sales.uar.   
  
For example:
         
         #file D:\Uniface\Uniface97\common\adm\dbms.asn
         
         [SETTINGS]
         $enhanced_edit          all
         $putmess_logfile        D:\Uniface\Uniface97\log\sales.log
         
         [RESOURCES]
         D:\Uniface\Uniface97\project\sales.uar

  5. On the Windows desktop, create a shortcut: Sales Order App and edit its properties.

Target |  UnifaceInstallDir\common\bin\uniface.exe /asn=..\uniface\adm\sales_app.asn sales_app For example: 
         
         D:\Uniface\Uniface97\common\bin\uniface.exe /asn=..\uniface\adm\sales_app.asn SALES_APP  
  
---|---  
Start in |  UnifaceProgramDataDir\project For example: 
         
         D:\Uniface\Uniface97_Date\project  
  
![Tip icon](../images/tip_icon.jpg)Tip: If UnifaceInstallDir or UnifaceProgramDataDir contain spaces, the paths need to be within quote marks. For example, "D:\Uniface\Uniface 9.7.01\common\bin\uniface.exe" and "C:\Users\jblow\Documents\Uniface 97 Development\project".

![Windows shortcut for SALES application](../images/shortcutProperties.png)

  6. Click the shortcut Sales Order App.

The application starts. Click Retrieve to retrieve the data.

![SALES application: SALES_ORDER form running in startup shell](../images/appStarted.png)

**Previous topic:** [Create a Startup Shell](tutorialCreateAppShell.md "In this step we create a startup shell \(SALES_APP\) that activates SALES_ORDER form.")

**Related Information**  

URR Files

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")