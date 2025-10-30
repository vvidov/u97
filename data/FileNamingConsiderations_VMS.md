[📋 Table of Contents](../toc.md)

---

# File-Naming Considerations on OpenVMS

The naming convention for files on OpenVMS is:

[ Directory]FileName.Extension;Version

The dot (.) is the directory separator and the directory path is enclosed between square brackets ([a.b]). The semicolon (;) is interpreted as a file version separator on OpenVMS; on other systems, it is removed. In path and file names, other special characters are passed 'as is' to the operating system. Uniface does not check the syntax of any such path name or file name. 

If Directory is preceded by a dot (.), the specified directory is relative to the current directory. 

For example [.sub1dir]test.txt;5

You can also specify files and directories using the Universal Naming Convention (UNC). For example, \\\DUA0\mydir is equivalent to DUA0:[mydir].

To keep your file names and directory names as generic as possible when you use file management Proc, use Uniface logicals in your assignment file to prefix the names with a VMS-specific device.

## OpenVMS Logicals

On OpenVMS, logicals can be used as disks in file name specifications. Uniface does not translate such logicals but assumes that the OS does this transparently. Therefore, logicals used as disks in Uniface file name specifications must end with a dot before the directory indicator (.]). If there is no dot, only file names may be appended, not directory names. If there is a dot, directories _must_ be appended. 

For example, the OpenVMS logical DISK1 could be defined as something like:

     DISK1 DISK$US:[APP.US.UNIFACE97.PROD.]

In the assignment, to address the root node of a disk, specify the path [000000]. For example:

     [RESOURCES]
    $Path:DISK1:[000000]   

Uniface uses paths in the [RESOURCES] section both with and without directory names appended, so a logical without dot will not work and a path with a logical but without a directory part will also not work.

![Tip icon](../images/tip_icon.jpg)Tip:  When defining paths in assignment files or Proc with VMS logicals, try the path with the DCL DIR command first. If it doesn't work on OpenVMS, it won't work for Uniface.

On disks of type ODS-2, all file names are translated to uppercase; on ODS-5 disks, this is not done, but file names remain case-insensitive. ODS-2 disks support only simple characters in the file and directory names, whereas ODS-5 disks support additional characters. 

Logicals can also act as search lists that specify multiple paths. For example, DCL$PATH usually has more than one path. Using such logicals in Uniface file name specifications is not supported due to its non-portability, and the result is undefined. Likewise, recursive file name specifications, for example [dir...], that cause DCL commands to traverse the entire directory tree under [dir], are not supported and the results are undefined. 

##  Versions

Directories under OpenVMS must always have version number 1. Rename operations that cause *.dir files to get different version numbers cause the directory to be inaccessible and are therefore not supported by Uniface. 

File specifications such as [a.b]c.dir are treated by Uniface as [a.b.c], but a version number cannot be used when dealing with directories. This also means that lfilerename "a.dir" "b.dir" is not allowed, even though OpenVMS treats a.dir as a file. You should use ldirrename "[.a]" "b" instead.

## Extensions

Because directories on OpenVMS always have the extension .DIR, no other extension is allowed. For example, $ldirlist "dir", "DIR" will return the names without .DIR. For the $lfileexists function, if the specified argument has no extension and is not already in directory format, it will first look for a file of that name and return 1 if such a file exists; if no such file exists, it then appends .DIR and tests if that directory exists, returning 2 if it does. When a file without an extension exists, but also a directory exists with the same name, 1 is returned to indicate that the file exists. When you want to explicitly test for the directory, use the [..] notation or append a slash or backslash. In this case, $lfileexists will not look for the file, but only for the directory. 

OpenVMS sometimes supplies default extensions when a file name without extension is used, whereas Uniface does not. When no extension is specified, Uniface implicitly adds a period as a suffix, so the OS knows that the file has no extension. This is done to ensure compatibility with other systems that do not have such features. 

## Creation Date

When querying creation times of files, each change made to the content of a file causes a new version of that file to be created, with a new creation date. The creation date and modification date of the new file version are the same. This differs from other systems, where a modification to the file content does not change the creation date. When writing portable code, you should not rely on $lfileproperties "file", "CREATIONDATE". 

Also, OpenVMS 7.2 and earlier versions do not have the concept of access date, but actually return the modification date. OpenVMS 7.3 and higher do know of it, but do not consistently set it, as is proven by 'dir/full file.txt'. The output for Accessed: is always <None specified>, no matter how many times you edit, type, change properties, or otherwise attempt to modify this file. Therefore the ACCESSDATE option of $lfileproperties is not supported on OpenVMS and returns -13 when specified. 

## Other Restrictions

  * Uniface does not accept the < and > signs, even though they are legal in OpenVMS DCL. 

  * Uniface does not accept a dot (.) instead of semi-colon (;) as a version separator, even though this is legal in OpenVMS DCL. It would be interpreted as an extension without a version. 

  * On OpenVMS 7.2., $lfileexists and $lfileproperties do not work for [000000] root directories. On OpenVMS 7.3. and higher, $lfileexists works and $lfileproperties works partiallyonly the FILEATTRIBUTES option of $lfileproperties does not work for [000000].

  * On OpenVMS, it is possible to create files and directories that have characters such as [, ], ., and others, in their names by using the ^ escape character. When used in file name specifications, this escape character is not supported by Uniface and the results are undefined. 

  * On an OpenVMS ODS-2 disk, some characters such as the @ symbol are illegal in file names. In situations where Uniface needs to write to an ODS-2, you can use $FILENAME_CHAR_SUBST to replace the illegal characters with legal characters of your choice.

**Related Information**  

Syntax of File and Directory Names

[$lfileproperties](lfileproperties.md "Return the properties of the specified file, directory, or zip archive, ignoring any file redirections in the assignment file.")

[$ldirlist](ldirlist.md "Return the contents of the specified directory.")

lfilerename

ldirrename

[$FILENAME_CHAR_SUBST](FILENAME_CHAR_SUBST.md "On OpenVMS, replaces characters in file names.")