# Introduction 
This project is intended to modify the CoffeeMaker system in order to make it role based where there is a separation between staff and customer. Currently, the developed program does not distinguish between staff and customers, exposing the CoffeeMaker system to users whose only role is to order beverages.  

The final product will be able to separate users into staff and customer roles. Customers can order beverages and pick up their orders while staff are able to fulfill customers' orders in a versatile way where Order queues of beverages are re

# Glossary
There are currently 2 roles in the coffeemaker system which are our staff and customers. The role of a user determines their capacity and functionality. 

* **Staff**:  a user who has full control over the coffeemaker system. Staff are able to update the coffeemaker's inventory, edit and make recipes, and fulfill customers' orders. 
* **Customer**: a user who is able to order beverages from the coffeemaker system. 


# Functional Requirements
See the sidebar for a list of UCs

# Non-Functional Requirements 
* NFR1.  The system should be able to handle multiple concurrent users and process orders quickly
<br/><br/>
* NFR2. The modified CoffeeMaker system should ensure secure user(staff and customer) authentication and authorization to prevent unauthorized access to the system's sensitive data, functionalities, and resources.
<br/><br/>
* NFR3. The system should be compatible with multiple devices and operating systems to make sure all users have access to the system
<br/><br/>
* NFR4. The system should be easy to use and have accessibility features for all types of users including those with disabilities
<br/><br/>
* NFR5. The system should maintain an order queue so they are completed in order as the customers place their order 
<br/><br/>
# Constraints
* C1. The backend should be implemented using Java and the Hibernate tools
<br/><br/>
* C2. FrontEnd must be implemented using AngularJs, HTML, and CSS. No other language or tools are allowed
<br/><br/>
* C3. The main branch should be passing at all times, demonstrating all tests pass, sufficient code coverage, and no program analysis errors
<br/><br/>
* C4. During an interaction with development, code changes must be conducted through the development branch before being merged into the main branch
<br/><br/>
* C5. Issue Processes must document all enhancements, general and bugs as an issue
<br/><br/>
* C6. Issues are assigned to team members using feature-based roles and all commits should be associated with an issue through an # mention in the commit
<br/><br/>
* C7. All JUnit Tests are written using Junit5 and are high quality
<br/><br/>
* C8. All static analysis notifications including checkstyle are resolved when pushed into main
<br/><br/>
* C9. The project must use Maven for build automation and managing project lifecycle phases
<br/><br/>
* C10. Each unit of work or feature needs to be in its own topic branch (example: unityID/uc1-wireframe-design)
<br/><br/>
* C11. Passing Unit Tests that cover 70% of statements and passing acceptance tests as outlined in the system test plan document

