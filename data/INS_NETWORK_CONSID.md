[📋 Table of Contents](../toc.md)

---

# Environment Considerations for Ingres

## Network Considerations

Use the Uniface Server for transparent network connectivity. Alternatively, the Ingres networking facility also provides transparent connectivity. 

## System Parameters

The II_SYSTEM environment variable must be set to the correct value before you can install, build, or run Uniface with Ingres. 

The II_DECIMAL environment variable cannot be used with Uniface. 

This environment variable sets the representation of the decimal sign to a comma, instead of the default point. When set, Ingres expects numeric data to be offered with a decimal comma (,), rather than a point (.). Because the Uniface Ingres drivers always pass numeric data to the database using a decimal point, storing decimal data from Uniface fails when II_DECIMAL is set, because the data is not in the correct format. 

If you want to change the decimal point (.) to a comma (,), you must do this within Uniface.