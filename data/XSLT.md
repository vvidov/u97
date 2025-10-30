[📋 Table of Contents](../toc.md)

---

# XSLT

The Extensible Stylesheet Language for Transformations (XSLT) is an XML-based language for expressing transformations to the structure of XML streams. Given a well-formed XML stream as input, XSLT can be used to construct an output in XML or other character-based output formats. 

You can use XSLT to transform XML into HTML for display on the Web or text formats, such as comma-separated lists. It is also commonly used to transform XML into a new XML structure. This includes: 

  * Altering nodes in the XML stream. For example, converting elements to attributes, or adding or removing a node. 

  * Changing the precedence of items in the XML stream. For example, sorting the content of an XML stream alphabetically. 

Uniface provides a component API ([USYSXSLT](USYSXSLT.md "USYSXSLT is a Uniface component that provides services for transforming XML streams at runtime using XSLT stylesheets.")) to transform XML streams at run-time. You can edit and test XSLT files using the XSLT Workbench. 

## How XSLT Works

XSLT is a rule-based language. An XSLT processor matches patterns in the input XML stream with rules in the XSLT stylesheet, and applies an output template specified by the rule. For example, to find an attribute named myAttribute and output the attributes value in an element named <myElement>, you could use the following template: 

     <xsl:template match="@myAttribute"> <!--Apply this template to myAttribute. -->
       <xsl:element name="myElement">  <!--Create element myElement. -->
          <xsl:value-of select="."/>   <!--Insert
    the value of myAttribute.-->
       </xsl:element>
    </xsl:template>                    <!--End
    of template.-->

This XSLT template creates the following fragment of XML: 

     ...<myElement>AttributeValue</myElement>...

## Learning More About XSLT

XSLT is a rich language with many statements and functions. The language is unique in several respects, such as its treatment of variables, the data types allowed, and the handling of processing flow. As such it is recommended to consult specialist sources devoted to XSLT. 

The specification for XSLT is issued by the  World Wide Web Consortium . 

For more information, see [Examples of XSLT](Examples_of_XSLT.md).

**Subtopics**

  * [Developing XSLT Stylesheets](Edit_XSLT_stylesheets.md)  
You can use the XSLT Workbench to define and test XSLT style sheets.
  * XSLT Workbench  
The XSLT Workbench is a tool for creating and testing XSLT stylesheets. 
  * [Examples of XSLT](Examples_of_XSLT.md)