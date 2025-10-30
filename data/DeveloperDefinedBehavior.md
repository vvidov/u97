[📋 Table of Contents](../toc.md)

---

# Developer-Defined Behavior

Developer-defined behavior mainly equates to Proc code in triggers. Any Proc code that you place in a trigger, whether it is an adjustment of default Proc supplied by Uniface or entirely self-written, results in developer-defined behavior when that trigger is activated. 

Developer-defined behavior also equates to the way you interpret relationships when defining your component, as this can determine which triggers are activated when the structure editor processes certain functions. You cannot force the structure editor to activate some triggers instead of others, nor can you change the trigger activation sequence, but the way you organize entities on the component can have this implicit effect. 

Consider the ^STORE function, for example (see the figure). If you have defined a one-to-many relationship with the one entity inside the many entity, ^STORE causes the structure editor to activate the Write Up or Delete Up trigger for the up entity, instead of Write or Delete. 

This happens because the default behavior of Write is defined by a write Proc statement, which is not usually suitable for an up entity in this situation. After all, you expect the people in departments to change but the departments to remain fairly static, and you would not expect to be allowed to update the DEPARTMENT entity in a component dealing with the people in the departments. Uniface therefore, leaves the Write Up trigger empty by default. 

Figure 1. Different triggers activated depending on how the entities are drawn (painted)  
![Graphical content.](../images/differenttriggersactivated.jpg)