[📋 Table of Contents](../toc.md)

---

# Determine Application Changes Required

Before you can plan and assess the work involved in migrating your applications, you need to determine the application changes that are actually required. You may need to make changes in your Uniface application as a result of:

  * Changes in the infrastructure

  * Changes in Uniface

  * Use of new Uniface functionality

You also need to analyze the application to plan and execute testing of the migrated application before putting it into production. Analyzing your Uniface applications will help you determine whether a phased migration is possible, where source code changes can be expected, the number of source code changes, and the amount of work required to implement the source code changes. During testing, it helps to analyze the problem to find out where the fixes are needed. For more information, see [Analyze the Uniface Application](AnalyzeFunctionalAreas.md).

## Changes in Infrastructure

Changes in infrastructure may require that changes be made in the application. Some products might need to be replaced by another products, or at least by other versions of the products. Often this results in changed or discontinued functionality, or at least changes the behavior of the product. This can result in changed behavior of parts of your application, parts that do not work, or even software crashes. For example:

  * Using another database, or even another version of a database, can result in stored procedures that do not work.

  * Using another operating system, or even another version of an operating system, can result in changed behavior or crashes of 3GL components.

  * Using another operating system can result in (batch) scripts returning many error messages.

Although symptoms of problems are often visible in Uniface components, they are not necessarily caused by Uniface. Using the created overviews of the current and new infrastructure, you can detect these problem areas and plan tasks to test them and change source code if necessary.

Changed behavior in one of the products is the most complex problem to tackle, especially if you do not know exactly what is changed. For example:

  * Databases and database connectors influence the storage of data in the database.

  * Operating systems influence the precision of numbers.

  * Operating systems and GUI-drivers influence the appearance of widgets, fonts, and focus handling.

The only way to be sure that your application still works as required after migration is to test it extensively. Although Uniface supplies you with as much information as possible, we recommend that you plan enough time for testing. Uniface can run in a large number of configurations, making it virtually impossible for your tests to cover everything.

## Changes in Uniface

Changes in Uniface behavior can result in behavioral changes in your Uniface source code due to, for example:

  * Bug fixes

  * Changes to functionality to make it more consistent or to enable new functionality

For more information, see What's New in Uniface 9.