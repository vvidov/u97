[📋 Table of Contents](../toc.md)

---

# $SERVER_SECRET

Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser.

$SERVER_SECRET { = } Value

## Values

Valueunique string, with a maximum length of 369 characters. The string should be long, complex, and hard to guess; for example, at least 64 characters and a combination of upper and lowercase characters, numbers, and symbols.

## Defaults

Assignment file: |  wasv.asn  
---|---  
Section: |  [WEB]  
Default value: |  Generated during installation  
  
## Description

To protect data fields with the NED syntax definition from being modified in the browser, they are protected with a hash-value. This value is calculated by the server and attached to the field when it is sent to the browser. On an AJAX request, this hash-value is sent back with the field data to the server, the server recalculates the hash-value, and compares it with the original. If the hash-values are the same, the field data is unchanged and accepted by the server. If the hash-values are not the same, a security error is generated and any further server-side processing should stop.

During installation, Uniface generates a unique key and assigns it to this setting, but you can provide your own key.

![Caution icon](../images/caution_icon.jpg)Caution:

The key should be kept secret, so you need to control access to the assignment file of the Web Application Server (by default, wasv.asn) so that only the Uniface Server (userver) process can read it.

     [WEB]
    $SERVER_SECRET = JIOhcvjsqj8vsadv;394hwe028*&^ijhe8762l;v93kns2-0gvr;b-05nm2k3;lkcv;flb0-76-u76-0g45nj348h&^Z

Version |  Change  
---|---  
9.7.01 |  Introduced. Replaces $WEBKEY.  
  
**Related Information**  

Web Application Configuration and Deployment