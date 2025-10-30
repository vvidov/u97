[📋 Table of Contents](../toc.md)

---

# Uniface-Defined Behavior

All structure editor functions have Uniface-defined behavior whether they activate triggers directly or not. You cannot define or redefine the behavior of structure editor functions, such as ^ZOOM and ^NEXT_OCC. Such functions do not directly activate triggers, but they do activate the structure editor. 

For example, you cannot change the relationship between the ^STORE function and the Store trigger, although you can choose to leave the Store trigger empty. In practice, however, Uniface-defined behavior means any structure editor function which does not have a direct relationship with a trigger of the same name. 

Figure 1. Uniface-defined behavior  
![Graphical content.](../images/exampleofunifacedefined.jpg)

As an example of Uniface-defined behavior, the structure editor processes the ^NEXT_OCC function by attempting to give focus to the next occurrence (if there is one) and place the cursor on it. If this is a valid action in the context, giving focus to the next occurrence has the effect of activating the Occurrence Gets Focus trigger for the occurrence that now has focus. If there is no next occurrence, the structure editor does this for the current occurrence. If the function is not valid in the current context, the structure editor simply ignores ^NEXT_OCC. 

You cannot change the behavior of such functions, for example, because there is no <Next Occurrence> trigger. You can only stop them being issued by excluding them from keyboard translation tables, and by remembering never to use them with the macro Proc statement.