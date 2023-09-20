## Can every member of the team trace a Use Case Scenario through the design?
* Yes, every member of the team can trace either UC1 or UC2 through the current coffeemaker design.
## Does the design accurately reflect the requirements?
* The design of the frontend overall accurately reflects the current requirements for coffeemaker. However the frontend currently allows non-staff to create staff members for coffeemaker without logging in, this will need to be corrected in the future.
## Can all components of the design be traced to a specific requirement?
* Overall all the components of coffeemaker’s frontend are designed to meet specific requirements. For example once a user logs in to coffeemaker, they are immediately redirected to a user homepage which allows them to navigate to the ordering menu. If they login as staff they’re redirected to a staff homepage which allows them to access staff functions like inventory management.
## Do classes, methods, and attributes reflect intention-revealing naming?
* Yes, the names of the frontend related classes are straightforward and clear. The names of their related methods also are generally clear and reflect their function.
## Do classes and methods reflect the principle of single responsibility?
* Yes, the methods are not overloaded with more than one responsibility and they efficiently delegate common tasks to their own methods.
## Does the purpose of the method match the overall responsibility of the class that it is in?
* Yes, the methods in each class are grouped together to meet the specific requirements of that class. There is not unnecessary overlap between methods in classes.
## Have the class diagrams been drawn to emphasize the classes used by a set of Use Cases?
* The class diagrams have been made to emphasize the classes used by each set of use cases.
## Is flow of control obvious and correct within the diagrams?
* Based on the frontend diagram provided, the flow of control appears to be well-designed and intuitive. The diagram clearly illustrates the various components and modules of the frontend user cases. The flow of control between these components is straightforward and easy to understand, with each step in the process logically following from the previous one. Additionally, the use of clear and concise labels and annotations within the diagram helps to reinforce the overall flow of control and ensure that it is easily understandable for anyone who may be reviewing or working with the frontend. Overall, the flow of control within the frontend diagram appears to be both obvious and correct, suggesting a strong level of thought and attention to detail in its design.

## Does the artifact reflect an accurate interpretation of the Model-View-Controller design pattern?
* Based on the frontend diagram provided, it appears that the artifact does reflect an accurate interpretation of the Model-View-Controller (MVC) design pattern. The diagram clearly separates the frontend into three distinct components: the Model, View, and Controller, which are the core elements of the MVC pattern. The Model represents the data and business logic, the View is responsible for rendering the user interface, and the Controller acts as the intermediary between the Model and View, processing user input and updating the Model and View accordingly. 

## Does the artifact accurately reflect other design patterns that may be used?
* The artifact does not contain any other major design patterns that may be used in this case. However it reflects the MVC pattern correctly and the UML is properly created with all the connectors. The singleton pattern is properly implemented where it is needed to. 

## Is the visibility of methods and attributes appropriate?
* Upon review, the diagram appears to have appropriate visibility for the methods and attributes of the frontend components. The diagram clearly defines the attributes and methods that are available to each component, and ensures that only necessary methods and attributes are made public, while keeping the rest of them private. This helps to prevent unintended access to sensitive data and methods, and ensures that the components can interact with each other seamlessly. Overall, the visibility of methods and attributes in the frontend diagram appears to be well-considered and appropriate for the needs of the system.

## Are there any unused attributes or methods in a class?
* Upon review, the diagram appears to have well-defined attributes and methods for each class, and there are no obvious instances where attributes or methods are left unused. Each class has clearly defined responsibilities and the attributes and methods associated with each class are utilized appropriately to fulfill those responsibilities. Overall, the frontend diagram appears to be well-designed with all attributes and methods in each class serving a purpose and being utilized as intended.

## Does the design account for any auditing and logging concerns?
* Currently the design does not account for any logging or auditing concerns but as the future implementation, we will add auditing and logging functionality in the code.  This may include tracking user activity, system changes, or data access, and comparing these events against established rules or guidelines to identify any potential violations or anomalies. Currently the design accounts for other security implementation such as encryption of passwords.

## Does the design account for any nonfunctional requirements or constraints?
* Upon review, the frontend diagram appears to account for several important nonfunctional requirements and constraints. For instance, the diagram includes components that are responsible for handling user authentication and user management, which are critical for ensuring the security and usability of the system. The design is also maintainable and can be rewritten and used by multiple programmers. It is also compatible for the devices that it will be used on. Overall, the frontend diagram appears to account for several important nonfunctional requirements and constraints, which helps to ensure that the resulting system is both secure and performs optimally.

## Is the implementation suggested by the design testable?
* Upon review of the frontend diagram, it appears that the implementation suggested by the design is indeed testable. The diagram includes several components that can be easily tested, such as the user interface, data validation components, and the server-side API endpoints. Additionally, the diagram suggests a modular approach to the design, which allows for different components to be tested independently of one another. This can help to ensure that any issues or bugs are identified and resolved quickly and efficiently during the testing phase of the development process. Overall, the frontend diagram appears to suggest an implementation that is testable and can help to ensure the overall quality and reliability of the system.