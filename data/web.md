[📋 Table of Contents](../toc.md)

---

# [WEB]

The [WEB] section contains assignment settings that are applicable to the Uniface Web Application Server (WASV). 

Default assignment file: |  wasv.asn  
---|---  
  
The settings in the [WEB] section control aspects of the HTML that is generated for dynamic and static server pages. For example, they enable you to define the URLs of application resources and to control field label bindings for static server pages. 

Although some settings have an alias in the [SETTINGS] section, the [WEB] section is preferred location. If an assignment setting occurs multiple times, the last value is used by Uniface, even if the alias is used.

## Settings

  * [$CODE_BASE](CODE_BASE.md "Specify the location of the web syntax applet files.")
  * [$HTML_GENERATION](HTML_GENERATION.md "Set the number of comment lines Uniface inserts in a web page generated from a server page.")
  * [$JS_BASE_URL](JS_BASE_URL.md "Specify the URL where JavaScript files for dynamic server pages are located at runtime.")
  * [$SERVER_SECRET](SERVER_SECRET.md "Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser.")
  * [$UNIFACE_RUNTIME_BASE_URL](UNIFACE_RUNTIME_BASE_URL.md "Specify the URL where the runtime JavaScript and CSS files for Uniface are located.")
  * [$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.")
  * [$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.")
  * [$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md "Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.")