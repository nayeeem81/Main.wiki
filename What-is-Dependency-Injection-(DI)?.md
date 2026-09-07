# Background:

1) We as a software engineer; we write code. The code usually solve a business problem. The output of the code is consumed by the business users to reduce the labor in the business processes. Software Users use User Interface (UI) using a computer, mobile or tablet device.
2) A software is developed with a lot of pieces and group of codes. The application process uses the piece of code when needed. Our objective is to write less code and use same code in multiple places. Usually, in object-oriented programming comes into the paradigms when complex problems are solved and each peace/group of codes are related & closely tied to each other. 

### Class:
When we create code for a class and want to use the class instances in different places of the solution architecture, we can do the instance creation in conventional methods. In the object-oriented method, the class is a small part of a bigger problem solving. The class implements an interface is a part which used in the software. 

### Interface:
We can create an interface and implement the interface in class. Implementing with the code with interfaces has some benefits. We can know the features of the interface. Example: a TV remote interface should perform the features of a TV while the Air conditioner, remote does the of the related features.


1) Interface & it's implemented class may be required in the entire scope of request response life cycle in a Web Application.
2) The class can be static and only one instance be used anywhere in the application architecture.
3) When a dynamic value during the request (point) is created. We want to the value in the bottom part or layer of the solution architecture; we can use interfaces.

### Dependency Injection:
Now, Interface is the integrated part of the Class (lifetime or scope) where we want to use the class features. We must have a defined pattern in the software architecture; how we will consume the interface & it's class implentation.

**This involves both: Lifetime of the class object and instantiation of the class.**


Dependence Injection is a method; how we will instantiate the class using interfaces. In this multi-tenant-based architecture, and .NET 8.0 Middleware uses the Dependency Injection extensively (for its build in framework code or the custom extension of the middleware architecture.

In this clean architecture; We have classes and interfaces:

1) Related to Multi-Tenant Architecture (extending the middleware for multitenancy)
2) Services (modules related to business domains)
3) Models (related database entity objects & tenancy related)
4) Repositories (related to database interaction)

**Most of the cases Dependency Injection is Constructor Dependency Injection.**

### In Program.cs we used the above services/classes registered (business, architecture or infrastructure). Later, the required interfaces in different layers/projects, we consumed the class object, and it's implemented methods using constructure injection. Only the registered class & interfaces can be used internally.