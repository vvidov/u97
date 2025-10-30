[📋 Table of Contents](../toc.md)

---

# Server Variables for Pre- and Post-Requests

The functions soap_pre_request() and soap_post_request() take a list of server variables as the first parameter. 

The *vars parameter is a null-terminated string in the UTF-8 character set. It is an unnamed Uniface list that contains a named list (SERVERVARIABLES) of the server variables supported by the Uniface Web Request Dispatcher (WRD). This named list contains information gathered in the Web server about the request. For more information about these server variables, see [$webinfo](webinfo.md "Return or set information about the current web request."). 

The format of the Uniface list is:

ServerVariable={Value1}{{LevelIndicator...}SeparatorVar2 = {Value2}}{{LevelIndicator...}SeparatorVar3={Value3}}... 

where:

  * ServerVariablename of a variable

  * Value1value of ServerVariable. 

Any Value can also be a Uniface list, as indicated by the presence of a LevelIndicator byte directly in front of the Separator byte. The value of an element in such an embedded list can also be a list, in which case two LevelIndicator bytes precede the Separator byte. 

The number of consecutive LevelIndicator bytes is the embedding level in the list. Uniface reserves the right to extend the information provided in this parameter at some future date, including adding other Uniface sublists, which is why this parameter is not a single-level Uniface list, but a Uniface list embedded within a Uniface list. 

  * LevelIndicatorlevel indicator byte of value 0x15

  * Separatorseparator byte of value 0x1b

  * { }optional

  * ...preceding element can be repeated

For example, the following is an unnamed Uniface list that contains the named list SERVERVARIABLES of the server variables: 

SERVERVARIABLES=REMOTE_USER= LevelIndicatorSeparatorREMOTE_HOST=127.0.0.1 LevelIndicatorSeparatorREMOTE_ADDR=127.0.0.1 LevelIndicatorSeparatorAUTH_TYPE= LevelIndicatorSeparatorPATH_INFO=/KURB112S LevelIndicatorSeparatorPATH_TRANSLATED=D:\uniface\webapps\uniface\KURB112S LevelIndicatorSeparatorSERVER_NAME=127.0.0.1 LevelIndicatorSeparatorSERVER_PORT=80 LevelIndicatorSeparatorSERVER_PROTOCOL=HTTP/1.0 LevelIndicatorSeparatorCONTENT_TYPE=text/xml;charset="UTF-8" LevelIndicatorSeparatorCONTENT_LENGTH=659 LevelIndicatorSeparatorREQUEST_METHOD=POST LevelIndicatorSeparatorREQUEST_URI=/uniface/services/KURB112S LevelIndicatorSeparatorSERVLET_PATH=/services LevelIndicatorSeparatorQUERY_STRING=

Note that the CONTENT_TYPE=text/xml;charset="UTF-8" variable contains and equals (=) sign. This format with two equal signs would normally indicate the name and start of a named Uniface list. However, because the level has not changed (there is only one LevelIndicator), it must be interpreted as an equal sign in the data. 

If at some future date we needed to append another list of information called NEWLIST, the above string might be extended as follows: SeparatorNEWLIST=NAME1=VALUE1LevelIndicatorSeparatorNAME2=VALUE2 _< Lev>__< Sep>_. 

**Related Information**  

soap_pre_request

soap_post_request