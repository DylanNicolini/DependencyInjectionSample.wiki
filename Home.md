* # Unit Testing Through Patterns of Dependency Injection
* The technology stack is as follows: 
+* A WCF service hosted in IIS
+* AutoFac IOC container
+* XUnit unit testing framework
+* Moq mocking framework
In the DependencyInjectionSample.WebHost an Inversion of Control container package known as AutoFac is used to inject the dependencies at runtime. A static class / method called the AutofacContainerBuilder.Build creates the dependencies that will be used throughout the runtime of the service. The SVC file that is found in this project references the AutoFac Service Host Factory for creation at runtime.
•	The DependencyInjectionSample.Tests project exemplifies the use of a combination dependency injection (DI) and mocking patterns to allow for increased testability. Ultimately this works best when practicing a TDD / Test-First development practice.
•	The EmployeeBusinessServiceTests.cs file displays the true power of dependency injection and specific concepts of mocking interfaces to test specific items of what would be, complex business logic. Encapsulating the business rules into specific classes (known as Validation Strategies) allows us to then inject specific rules for testing. This allows us to test the positive and negative use-cases for each rule independently of others.
•	The last set of tests in the EmployeeBusinessServiceTests.cs file show the path of creating an employee, independent of specific business rules. In this case it is not necessary to focus on what business rules / validation strategies are run. We only need to focus on the end result. Ultimately, the logic of this method is to validate that if the rules are not valid; that we do not call the create method at the data layer. We also must validate that if the rules do in fact return true; that the create method is called. The mocking library allows us to do this by creating the validation strategy generically through this framework and tracking how and when it is called.
