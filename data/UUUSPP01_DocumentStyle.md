[📋 Table of Contents](../toc.md)

---

# Document Style

Determines whether the generated HTML for a static server page allows the page to be submitted, or is for display only.

This option can only be selected if the component is selected in the Selected Objects field. It applies only to static server pages, not dynamic server pages.

## Fields

  * Fill outwraps the <x-entity> tags in a <form> tag with the attributes set as follows: 
        
        <form method="post" action="" onsubmit="return uSubmit(this);">

  * Display onlyno <form> tag is generated.