[📋 Table of Contents](../toc.md)

---

# debug

Start the interactive Debugger. 

debug

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The debug statement causes the component to enter debug mode. On the client in a GUI environment, it starts the Debugger form enabling you to enter debugging commands. On a client running in character mode, a debug command line appears at the bottom of the screen.

During the development process, it is quite common to place the debug statement in the application-level Switch Keyboard trigger. This statement should be removed once the system goes into production, or embedded in a conditional instruction so that it can only be invoked in specific circumstances. Alternatively, you can use the /deb switch to start the application and the Debugger.

## Debugging the Uniface Server

The debug statement is not implemented for the Uniface Server. The Debugger is neither started nor stopped at a debug statement. This is because a server process on Windows NT is not able to start a windowing application that needs a desktop to run on. 

To debug the server startup shell, you must start the Debugger before the Uniface Server is started, either manually or by means of the Uniface Router. If you want to run the Debugger on a different machine, you should configure a unique TCP port for the communication. 

The following example shows the use of the debug statement: 

     ;Exec trigger 
    debug
    edit
    end ; end trigger

## Example: Enabling the Debugger in a Deployed Application

To enable the debugger to be started in a deployed application:

  1. Add the following Proc code to the Switch Keyboard trigger of the startup shell:
         
         ; Switch keyboard trigger
         if ($logical("SwitchKeyboard") = "debug")
             debug
         endif

  2. If debugging is required for some reason in the deployed application, add SwitchKeyboard=debug to the [LOGICALS] section of the assignment file, and activate the trigger by pressing GOLD Y.

**Related Information**  

[Debugging Uniface Applications](Debugging1.md "Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.")

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

nodebug

Switch Keyboard

[Debugging in Character Mode](DebuggingInCharacterMode.md "On a client running in character mode, the debug Proc statement causes a debug command line to be displayed at the bottom of the screen.")

/deb