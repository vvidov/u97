[📋 Table of Contents](../toc.md)

---

# Calling Components in the Business Logic Tier

In a form, you can create an instance of a service once and use it everywhere during the subsequent user interactions. This does not work in a server page, so it is better to directly activate the service.

The instance of an attached service is deleted after the component that activates this service is deleted. 

The life cycle of an instance is different between a form and a server page. An instance of a form exists during all user interactions on this form after it is created. An instance of a server page exits only in the period when it handles a single HTML request. 

In a server page, the instance of the service only exists while handling one request. Therefore, it is best to directly activate the service instead of first creating a new instance of the service and activating the instance in other places. Alternatively, modify the Proc code to first check if the instance of the service exits before activates it. If it doesnt exist, then create a new one before activating it.

In the Web environment, it is best to close all transactions after a request is handled, unless you implement the transaction management to maintain the states of transactions.