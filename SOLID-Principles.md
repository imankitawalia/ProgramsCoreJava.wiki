# SOLID Principles

<img width="484" alt="image" src="https://user-images.githubusercontent.com/43350173/182040398-1c9be4ea-31a5-41f3-9f0a-8a232b8cfd90.png">


1.** Single Responsibility Principle - **“One class should have one and only one responsibility”
> > > Example, we have two classes Person and Account. Both have single responsibility to store their specific information. If we want to change the state of Person then we do not need to modify the class Account and vice-versa.

2. **Open Closed Principle** - “Software components should be open for extension, but closed for modification”
It means that the application classes should be designed in such a way that whenever fellow developers want to change the flow of control in specific conditions in application, all they need to extend the class and override some functions and that’s it. 

> > > If we take a look into any good framework like struts or spring, we will see that we can not change their core logic and request processing, but we modify the desired application flow just by extending some classes and plugin them in configuration files.

> > > For example, spring framework has class [DispatcherServlet](https://howtodoinjava.com/spring5/webmvc/spring-dispatcherservlet-tutorial/). This class acts as a front controller for String based web applications. To use this class, we are not required to modify this class. All we need is to pass initialization parameters and we can extend its functionality the way we want.

3. **Liskov’s Substitution Principle **- “Derived types must be completely substitutable for their base types”
This requires the objects of the subclasses to behave in the same way as the objects of the superclass.

> > > Example : Lets say we have a class Vehicle and its two sub-classes Car & Bus. Now, we can assign an object of type Car or that of type Bus to a reference of type Vehicle. All the functionality which is inherent in base class Vehicle, and is acquired by Bus and Car via inheritance, can be invoked on a reference of type Vehicle. Referring to the diagram above, it is possible to invoke methods like getSpeed() & getCubicCapacity() on a Vehicle reference which actually holds a Bus/Car object.The actual object’s overridden implementation of these methods will be actually invoked. This is exactly what the Liskov Substitution Principle also states – subtype objects can replace super type objects without affecting the functionality inherent in the super type.
 
4. **Interface Segregation Principle** - “Clients should not be forced to implement unnecessary methods which they will not use”
> > > Example : example. Developer Alex created an interface Reportable and added two methods generateExcel() and generatedPdf(). Now client ‘A’ wants to use this interface but he intends to use reports only in PDF format and not in excel. Will he be able to use the functionality easily?

NO. He will have to implement both the methods, out of which one is an extra burden put on him by the designer of the software. Either he will implement another method or leave it blank. This is not a good design.

So what is the solution? Solution is to create two interfaces by breaking the existing one. They should be like PdfReportable and ExcelReportable. This will give the flexibility to users to use only the required functionality only.

5. **Dependency Inversion Principle** - “Depend on abstractions, not on concretions”
In other words. we should design our software in such a way that various modules can be separated from each other using an abstract layer to bind them together.

> >  1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
> >  2. Abstractions should not depend on details. Details should depend on abstractions.

> > > > Example : The classical use of this principle of bean configuration in Spring framework.

In the spring framework, all modules are provided as separate components which can work together by simply injecting dependencies in other modules. This dependency is managed externally in XML files.

These separate components are so well closed in their boundaries that we can use them in other software modules apart from spring with the same ease. This has been achieved by dependency inversion and open closed principles. All modules expose only abstraction which is useful in extending the functionality or plug-in in another module.

