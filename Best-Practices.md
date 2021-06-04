[# SOQL vs SOSL](https://www.forcetalks.com/salesforce-topic/what-is-the-difference-between-soql-and-sosl-in-salesforce/)
### SOQL:
1) SOQL (Salesforce Object Query Language ) retrieves the records from the database by using “SELECT” keyword.
2) By Using SOQL we can know in Which objects or fields the data resides.
3) We can retrieve data from single object or from multiple objects that are related to each other.
4) We can Query on only one table.
5) Can query any type of field
6) Can be used in classes and triggers
7) DML Operation can be performed on query results
8) Returns records

### SOSL:
1) SOSL(Salesforce Object Search Language) retrieves the records from the database by using the “FIND” keyword.
2) By using SOSL, we don’t know in which object or field the data resides.
3) We can retrieve multiple objects and field values efficiently when the objects may or may not be related to each other.
4) We can query on multiple tables.
## Code - General
  - Keep the right visibility. Use "with sharing" for your class, or document why you would run without sharing
  - Don't code if you can configure it.
  - Do not hard code IDs & email addresses
  - Keep your code small. This will better manage the 3Mb limit, make you think on an optimized algorithm, and most of the time make your code faster. Ex: is it necessary to define a temporary variable that will be used only once?
  - Always code for performance.
  - Never use try..catch when the purpose is only to hide errors (with no code in the catch, or just a system debug)
  - Apex Callouts - Do not hard code credentials in the code. Use named credentials as endpoints to simplify authenticated Apex callouts and manage credentials through the Setup user interface.
  - Put outside the FOR loops invariants. Ex: Contact.sObjectType.getDescribe() or Schema.SObjectType.Contact.fields.getMap();
  - Do not call @future methods inside FOR loops. These methods should be bulkified and called after the loop.

## SOQL & DML in Apex
  - Use a DML for a list of records instead of 1 DML per record (bulk)
  - Do not perform DML inside of loops
  - Avoid SOQL queries statements inside loops (for, while..) 
  - Capability to order results, filter, query multiple objects in 1 query through relationships

## Triggers
  - Don't put the logic (incl. SOQL or DML) in the trigger, use a handler class.
  - trigger handle up to 200 records per execution.
  - Don't push trigger.New to the handler class method, you should filter on records that are in related scope. You will increase performance, reduce governor limits consumption, and limit regression risks when updating the class.
  - Create 1 trigger per event and per object. Multiple triggers for the same event of an object would not ensure that the execution order would always be the same, giving unpredictable behavior in production. Managing multiple events in the same trigger would reduce maintainability
  - Put bypass logic in the trigger for each handler class. This would prevent running some code for some users. For instance, a technical user doing data migration will have improved performance if some business logic is not triggered

## Test Classes
  - Prefer creating multiple testMethods in a test class instead of one big method. Benefit is maintainability
  - Avoid using seealldata=true in test classes to avoid conflict (locking contention) with real production data
  - Always assert() in test methods
  - Leverage a @testSetup method to reduce execution time and increase maintainability
  - Test the limits (bulk)
  - Use test.startTest() after data preparation and test.stopTest() before asserts

## Logic Design
  - Use Apex code as the last consideration.
  - Manage configuration limits: number of workflows, of filtered lookups
  - Any item configured should have comments in the description attribute
  - Enforce naming conventions
