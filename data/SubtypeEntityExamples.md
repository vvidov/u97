[📋 Table of Contents](../toc.md)

---

# Subtype Entity Examples

You can use subtypes to model multiple relationships, roles in a relationship, or to use the same entity more than once in a component, as shown in these examples.

## Example: Using Subtype Entities to Define Multiple Relationships

An athelete can have a country of birth and a country represented. To implement this in Uniface, you can use subtype entities to represent the different roles that country can have in the relationship.

When you define the component data structure using the COUNTRY and ATHLETE entities, Uniface searches for the relationship defined between COUNTRY and ATHLETE to determine which foreign key to use in ATHLETE.

To define the second relationship, you must define one of the entities as a subtype and create a relationship between them (for example, COUNTRY_REPRESENTS to ATHLETE). When you draw COUNTRY_REPRESENTS and ATHLETE on a component, Uniface automatically knows which foreign key to use in ATHLETE .

The entity you define as the subtype depends on how you want to represent the relationship. The most thorough way is to define four subtypes, two for each entity, and define the relationships between the subtype names.

## Example: Using Subtype Entities to Define Roles in a Relationship

For example, if you define a person entity, each person can have one or more roles. Using a radio group to indicate the roles a person has, a person can be:

  * An athlete

  * A trainer

  * A manager

If you use subtypes to implement this relationship, you can use different Proc code in the Read trigger of each subtype to ensure that only the correct person records are retrieved for each subtype (for example, read u_where (TRAINER)).

When you define relationships with other entities, you must define the relationships between the correct role subtypes.

## Example: Using a Subtype More Than Once on a Component

Use a subtype to use an entity more than once on a component. For example:

A component contains the entities ATHLETE, RACE, and CITY. The component displays the name of the race and the city where the race is situated, all the athletes taking part in the race, and the cities they represent. In Uniface, you cannot use the CITY entity twice on the same component.

To overcome this, you can define a subtype of CITY (for example, CITY_REPRESENTS), and define a relationship between ATHLETE and CITY_REPRESENTS.

You can draw a relationship between RACE and CITY in the component. However, when you draw the relationship between ATHLETE and CITY, use the CITY_REPRESENTS subtype.