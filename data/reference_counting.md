[📋 Table of Contents](../toc.md)

---

# Reference Counting

An object that is managed using a handle keeps track of all the places where a reference to it is stored. When the number of references to the object drops to 0, it is deleted. The object stays alive as long as there are still references to it. The number of references to an object is known as its reference count.

The reference count is: 

  * Set to 1 when it is created.
  * Increased by 1 whenever another handle references it.
  * Decreased by 1 whenever a handle that referenced it is assigned another value, or whenever the handle variable goes out of scope.

For example, consider handles to a component instance:

     variables
      handle vHandle1, vHandle2
    endvariables
    
    newinstance "myComponent", vHandle1 ![Reference to callout number 1](../images/zzCallout1.png)
    vHandle2 = vHandle1 ![Reference to callout number 2](../images/zzCallout2.png)
    vHandle1 = 0  ![Reference to callout number 3](../images/zzCallout3.png)
    vHandle2 = 0  ![Reference to callout number 4](../images/zzCallout4.png)

![Callout number 1](../images/zzCallout1.png)|  Reference count = 1; component instance object is created, returning 1 handle  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Reference count = 2; component instance handle is copied to another handle  
![Callout number 3](../images/zzCallout3.png)|  Reference count = 1; reference count of first handle is set to 0  
![Callout number 4](../images/zzCallout4.png)|  Reference count = 0; there are no longer any handles the reference the object, so it is deleted  
  
![Note icon](../images/note_icon.gif)Note:  When you use handles, you do not have to use the deleteinstance statement to remove instances. This is done automatically by Uniface.