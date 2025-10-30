[📋 Table of Contents](../toc.md)

---

# Define and Create UAR Files in the Development Environment

Before deploying a Uniface application, you need to create a Uniface Archive (UAR) file containing the runtime files. 

The Development Environment provides a tool for define a UAR file definition, which is then used to generate UAR files. Such a definition is useful for maintaining a consistent list of the contents of UAR files that are periodically updated.

![Note icon](../images/note_icon.gif)Note: For standardized deployment, you can also create and manipulate UAR files using the Uniface Resource Manager, a command-line utility. For more information, see urm.

  1. **Create the UAR Definition**.

     1. Choose Go To ► Administration ► Deployment Archive and open an archive or create a new one. 

The Define Deployment Archive  form is displayed. 

     2. For a new archive, enter the Description and Readme text to be included with the new archive, and the File Name. 

All archive files have a default file extension of .uar. It is recommended that you accept the default file extension.

UARs that are to be deployed on the iSeries should have an archive name that is not longer than 10 characters, and uses only letters and digits.

![Tip icon](../images/tip_icon.jpg)Tip:  If the person deploying the application needs to modify assignment file settings, it is a good idea to include example settings in the Readme file or in a sample assignment file. 

  2. **Add objects to the UAR**.

     1. For each type of object to be added, select an object type in the Selection Scope field and click Add. 

It is recommended that you not include URR files and DOL files in the archive list. If you deploy using the classic deployment approach, these files are rebuilt by the deployment utility. If you deploy using the standardized approach, global objects can be added to the UAR directly.

     2. In the resulting selection form, choose the items you want to include and click Add to Archive. 

     3. When you finish using the selection form, click Close to return to the Define Deployment Archive form.

  3. **Add external files to the archive, if necessary**.

     1. Select the Files in the Selection Scope and click Add.

     2. Select the Source Folder containing the files you want to add.

     3. Optionally, select the Target Folder for the files.

        * Avoid specifying absolute paths for the destinations of files on the target platform, either by qualifying target file names or by overriding the name of the destination file. Instead, use the deployment utilitys assignment file to direct files to their intended target location at deployment time.

        * You can use the Uniface logical paths USYS:, USYSADM:, USYSBIN:, and USYSLIB: to put files in specific directories.

        * The deployment utility udeploy does not create directories _on the fly_. If you have not set up the proper environment on the target platform, the utility will report errors in situations that it cannot resolve, such as locked files, read-only files, nonexistent directories, and so on.

        * For Unix, VMS, and AS/400 target platforms, follow their file-naming conventions and restrictions for the names of destination files. 

For more information, see Destination File.

     4. Click Add to Archive to add the selected objects to the archive list on the Define Deployment Archive form.

     5. Optionally, edit the Destination File for each selected file to specify a different file name.

By default, the destination file name is the same as the source file name.

  4. **Checking the Archive Contents**.

To the left of each object is an icon that indicates the current validation state of each object. Only valid objects will be included in the archive file, so if you have invalid objects, you need to compile them. 

     1. Click Check or choose File ► Check Objects to refresh the icons for the validation state of all objects in the list.

     2. If any objects have a red x icon, choose File ► Compile All. 

Alternatively, select the object and click Compile.

     3. If any objects still have an invalid state, analyze and correct the problem. For more information, see [Correct Object Validation State](correctingObjectValidationState.md "Each object in the archive list has an icon to the left indicating its current validation state. An object is valid if it is located in the correct locations for successful deployment.").

  5. **Complete the Archive**.

     1. Optionally, select Include signatures for Uniface components. 

Each time you change this option, the object list is automatically rechecked to refresh the icons for validation state.

     2. To save the information on the form to the Repository, click OK. 

You can come back to this form later to resume work on the archive.

     3. When you are satisfied that the list is correct and complete, click Archive to write the contents of the form to the archive file created using the specified File Name. 

The file created will have an extension .uar and, if you approve the warning about creation, will replace any existing file having the same name.

**Subtopics**

  * [Correct Object Validation State](correctingObjectValidationState.md)  
Each object in the archive list has an icon to the left indicating its current validation state. An object is valid if it is located in the correct locations for successful deployment.

**Related Information**  

[Deploy Using the Classic Approach](ClassicDeployment.md)

Deploy Using the Standardized Approach