[📋 Table of Contents](../toc.md)

---

# [single_instance]

This section is used to control whether applications can have more than one instance running.

ApplicationName=WindowTitle

## Arguments

  * Applicationname of the Uniface application startup shell

  * WindowTitlename of the application label

## Description

When a new instance of a Uniface application is started, Uniface first checks whether that application is listed under the [single_instance] section. If so, it looks for a window that starts or ends with the specified title. The title string is not case sensitive. If such a window is found, the focus changes to the existing application, and a second instance is not started. 

For example, to prevent a second instance of the Uniface Development Environment from being started, enter the following definition: 

    [single_instance]
    IDF=Uniface Nine