[📋 Table of Contents](../toc.md)

---

# Remotely Validating XML Streams

You can use XML streams to pass data to another component for validation. This process is known as remote validation. The benefit of remote validation is that validation logic can be centralized and located in dedicated validation components.

To remotely validate an XML stream: 

  1. Send the data as an XML stream to the validation component. The XML stream must include the id, crc, status and valerr attributes for all entity elements in the XML stream, and include the valerr attribute for all field elements.

  2. Load the data from the XML stream into the validation component, and reconnect the data to component and database data, using reconnect or retrieve/reconnect.

  3. Validate the data. If necessary, modify the On Error triggers to set values for the errormsg property of $occproperties and $fieldproperties. Exit the On Error trigger with a negative value, for example return -1.

  4. Send the data back to the initial component as an XML stream using the id, crc, status, and valerr attributes. Values for errormsg are placed in the valerr attribute by the xmlsave statement.

  5. Load the data from the XML stream into the initial component. Each valerr attribute encountered by xmlload fires an occurrence-level or field-level On Error trigger, with $error is 0161.

**Related Information**  

[Attributes in Uniface XML Streams](Attributes_in_XML_streams.md "Uniface uses attributes in XML streams to store data processing information and to define custom attributes.")

Uniface XML Stream Processing

xmlsave

xmlload

reconnect

retrieve/reconnect