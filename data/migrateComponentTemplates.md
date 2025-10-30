[📋 Table of Contents](../toc.md)

---

# Migrate Component Templates

The Migrate Repository Utility migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates. There are no options.

During migration, the Migrate Repository Utility examines each imported component template to find out which components use it, and creates typed templates for each required component type. For example, the migration of a component template that is attached to both a form and a report in Uniface 8 results in a form component template and a report component template in Uniface 9, each attached to the Uniface 9 form and report, respectively.

![Note icon](../images/note_icon.gif)Note: Running the Migrate Repository Utility multiple times can result in redundant clones of a given typed template. For example, if you migrate a V8 form (FORM1) that uses a V8 (untyped) template, you will get a V9 form and a V9 form template. If you later migrate another V8 form, FORM2, that uses the same V8 template, you will get a V9 FORM2 and a duplicate of the original template, another typed Form template named, for example, Template_1 that is identical to the earlier V9 form template.