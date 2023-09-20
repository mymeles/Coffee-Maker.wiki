## Can every member of the team trace a Use Case Scenario through the design?
* Yes, every member can trace a use case scenario through the design
## Does the design accurately reflect the requirements?
* Yes, the backend design generally accurately reflects the current requirements of coffeemaker. However the current backend implementation requires the user to select if they're logging in as staff or customers to provide the correct page redirection. This should be changed in the future.
## Can all components of the design be traced to a specific requirement?
* Yes, the components of coffeemaker's backend design can be traced to specific requirements in the system.
## Do classes, methods, and attributes reflect intention-revealing naming?
* Yes, the classes and methods of coffeemaker's backend design have straightforward and clear names to prevent confusion.
## Do classes and methods reflect the principle of single responsibility?
* Yes, the classes and methods of reflect the principle of single responsibility. For example when a user password is set the user class is not responsible for encrypting the string, that job is passed to an encryption function in the security package.
## Does the purpose of the method match the overall responsibility of the class that it is in?
* Yes, the methods have been grouped together to reflect the responsibilities each class has.
## Have the class diagrams been drawn to emphasize the classes used by a set of Use Cases?
* Yes, the class diagrams have been made to emphasize the classes required to meet each usecase.
## Is flow of control obvious and correct within the diagrams?
* Yes, based on the provided backend diagrams the flow of control appears well designed and clear. The diagram illustrates the various components required for each use case and the flow of control between each step is clear to understand.
## Does the artifact reflect an accurate interpretation of the Model-View-Controller design pattern?
* Yes, the frontend diagram appears to reflect an accurate interpretation of the MVC design pattern. The diagram clearly separates the backend into the Model, the View, and Controller. 
## Does the artifact accurately reflect other design patterns that may be used?
* The artifact doesn't contain any other noteworthy design patters that may be used in this case. However it reflects the MVC design pattern, and the UML is created with all the correct conventions.
## Is the visibility of methods and attributes appropriate?
* Yes, the current methods do not provide unnecessary visibility where not needed to help minimize security risks. 
## Are there any unused attributes or methods in a class?
* No, upon review there doesn't appear to be any methods in our classes that are unused in our classes. Additionally each class has clear responsibilities that come into use within the current system.  
## Does the design account for any auditing and logging concerns?
* No, currently the design doesn't account for auditing or logging concerns. In the future as implementation progresses these functionalities will be added into coffeemaker.
## Does the design account for any nonfunctional requirements or constraints?
* Yes, the backend design appears to account for our nonfunctional requirements and abides by our constraints. For example the design allows for the encryption of user passwords before they're stored in the database, which if not done would provide a security risk
## Is the implementation suggested by the design testable?
* Yes, the current design is testable and includes components that can tested both automatically with written test cases and manually. Additionally the design is modular which allows for the different system components to be individually tested