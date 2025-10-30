[📋 Table of Contents](../toc.md)

---

# Messages and Log Files

All Uniface applications can be configured to create log files that document actions and events, as well as warning and error messages. You can use Proc instructions to generate messages and assignment settings to generate log files. You can also control the type of events that are logged. 

During development and testing, messages in log files are useful for debugging purposes. In a deployment environment, log files can be used to monitor application activity. However, if too much information is logged, this can negatively affect performance, so you need to find a balance between the information monitored and the impact it has performance. 

## Messages

Runtime messages are sent to the message frame, or if the message frame is not available, to the transcript window (for example, when the application is started or when it is run in batch mode). If logging is enabled, they are also sent to log files. Runtime messages can include: 

  * Messages explicitly set by the $putmess and putmess Proc instructions.

  * Error, warning, and information messages.

  * Messages about I/O activity and other events, as determined by the message level. The message level is a number that represents one or more categories of information, such as network messages, operation activations, or I/O requests. For more information, see [I/O Message Levels](I_O_message_level.md "Most of the messages that appear in the message frame are those that are determined by the I/O message level. The I/O message level is a number that is determined by adding up the codes of the desired messages.").

To control the type of events that are logged, you can set the message level in Proc (using $ioprint), in the assignment file (using $IOPRINT), in the startup shell, or when starting the application (using /pri). 

Table 1. Proc for Messages Proc Instruction |  Description  
---|---  
[$putmess](putmess.md "Return or set the contents of the message frame.") (and [putmess](putmess.md "Append text to the message frame.")) |  Return or set the contents of the message frame.   
[clrmess](clrmess.md "Clear all text from the message frame and message line.") |  Clear all text from the message frame and message line.   
[$ioprint](ioprint.md "Return or set the message level in the message frame.") |  Return or set the message level of the message frame  
  
## Log Files

When log files are enabled, messages are sent to both the message frame and the log file. 

To enable log files, and specify their name and location, use the $PUTMESS_LOG_FILE setting in the assignment file of the application. During installation, the value of this setting in the Uniface Server and Uniface Router assignment files is set to the UserData\log directory. (On Windows, the default location for user data, is C:\Users\UserAccount\Documents\Uniface Version.)

Table 2. Assignments for Log Files Assignment Setting |  Description  
---|---  
$PUTMESS_LOG_FILE |  Copies the message frame contents to one or more files.   
$TRANSCRIPT_LOG_FILE |  Copies the Transcript window contents of the Uniface Development Environment to one or more files. The Transcript window is   
[$IOPRINT](IOPRINT.md "Specify the types of messages sent to the message frame or log file.") |  Sets the message level, which determines the type of information that is logged.  
  
When setting $PUTMESS_LOG_FILE and $TRANSCRIPT_LOG_FILE you can add optional parameters that enable you to use rotating log files. The first and most recent file always has the name specified in the assignment setting. When the current log file reaches a maximum size, the file is renamed by adding a sequential number to the name. This is repeated until a specified maximum number of log files is reached, and then the oldest is deleted as new log files are created. As files are renamed, any existing file with that name is deleted. 

**Related Information**  

Proc Profiling and Tracing