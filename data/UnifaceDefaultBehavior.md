[📋 Table of Contents](../toc.md)

---

# Default Trigger Behavior

All triggers have a default behavior, even if this is to do nothing. Entering your own Proc code in a trigger, or changing the default one, overrides this default behavior. The default behavior for most triggers is to do nothing because they contain no Proc code by default, and they do nothing when left empty. 

Uniface fills some triggers with default Proc code. You can change or replace this default Proc code. For example, the default Proc in the Write trigger is write, which causes Uniface to write the current occurrence to the database. There is no default Proc in the Write Up trigger, and the default behavior of this trigger is to do nothing. 

If you want to write occurrences of up entities to the database, you have to override the Uniface default behavior of the Write Up trigger by coding a write Proc statement in the Write Up trigger. 

Some triggers have default behavior if left empty. For example, a form with an empty Execute trigger still appears and you can still work as if you had coded an edit statement in the trigger. This is also Uniface default behavior. This is because the purpose of the trigger is clear, and it is not dangerous for the functionality of that trigger to be available by default. Indeed, if an empty Execute trigger did nothing by default, it would mean that you could not run a form without first coding a Proc module in that trigger. 

**Related Information**  

[Default Proc for Triggers](defaultProcForTriggers.md "Uniface default definitions are used when you create or generate a new startup shell, component, entity, or field. The defaults are stored in the Repository as regular definitions with reserved names.")