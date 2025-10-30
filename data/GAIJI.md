[📋 Table of Contents](../toc.md)

---

# $GAIJI

Allow the use of Japanese Gaiji characters.

$GAIJI{=} true | false

## Arguments

  * trueJapanese Gaiji characters are enabled. The Unicode private area E000F8FF is not available for other purposes, because it is used for mapping the Gaiji characters.

  * falseGaiji characters are disabled but the Unicode private area E000F8FF is available.

## Defaults

Assignment file: | client assignment files  
---|---  
Section: | [SETTINGS]  
Default value: | true