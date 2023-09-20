# Task Flows 
## Scenario 1
A staff logging into the coffeemaker successfully
|User |1. Gather all information for logging into a staff account. Information includes a unique username and a password.|2. Select the option “login”| 3. Select the option “staff” |4. Input valid information for the staff login information. | 5. Hit the login button. |
|-|-|-|-|-|-|
|System |       | Create a clickable button with descriptive text inside it that is displayed on the main page of the coffeemaker application. | Create a clickable button with descriptive text inside it displayed on the page followed through the previous flow| A page with a text field for entering a username and password for the staff login information.| A clickable button will log in to the staff account.  |
| Consideration | |The button should be displayed middle center of the page.|The button should be displayed middle center of the page.| Required fields<br> User Name: <br> Password: <br>Repeat Password: <br>These fields are required. The password is a 6-20 character field length. The information should exist in the coffee maker system for the staff user to log in. | After successfully logging into the staff account the user is prompted to a page where there are multiple functionalities the staff user is allowed to do. Such add Ingredients, add recipes, updating ingredients, and editing recipes.  |

## Scenario 2
A customer logs into the coffeemaker successfully 
| User | 1. Gather all information for logging into a customer account. Information includes a unique username and a password. |2. Select the option “login”| 3. Select the option “customer”| 4. Input valid information for the customer login information. | 5. Hit the login button. |
|-|-|-|-|-|-|
| System| | Create a clickable button with descriptive text inside it that is displayed on the main page of the coffeemaker application. | Create a clickable button with descriptive text inside it displayed on the page followed through the previous flow. |A page with a text field for entering a username, and password for the customer login information.|A clickable button will log in to the customer account. |
| Consideration| | The button should be displayed middle center of the page.| The button should be displayed middle center of the page.| Required fields<be> User Name: <be> Password: <br> These fields are required. The password is a 6-20 character field length. The information should exist in the coffee maker system for the customer user to log in.|After successfully logging into the customer account the user is prompted to a page where there is only one functionality the customer user is allowed to do. Making coffee. |

## Scenario 3
A user tries to login into the coffeemaker unsuccessfully 
| User | 1. Gather all information for logging into a customer or a staff account. Information includes a unique username and a password. | 2. Select the option “login”| 3. Select the option “customer” or staff | 4. Input no information for the customer or staff login information. | 5. Hit the login button and observe the results.   |
|-|-|-|-|-|-|
| System | | Create a clickable button with descriptive text inside it that is displayed on the main page of the coffeemaker application.| Create a clickable button with descriptive text inside it displayed on the page followed through the previous flow. | A page with a text field for entering a username, and password for the customer or staff login information. | If the values for the required fields have not been entered then the user is not logged in and the user is prompted to enter the values again. |
| Consideration | | The button should be displayed middle center of the page. | The button should be displayed middle center of the page. | Required fields<br> User Name:<br>  Password:<br> These fields are required. The password is a 6-20 character field length. The information should exist in the coffee maker system for the customer user to log in.| The fields highlighted are a light red showing the inputs required. A message should also be displayed to let the user know that inputs are required. |

## Scenario 4
A user tries to login into the coffeemaker unsuccessfully with the wrong password. 
| User | 1. Gather all information for logging into a customer or a staff account. Information includes a unique username and a password. | 2. Select the option “login” | 3. Select the option “customer” or staff | 4. Input no information for the user name correctly and puts the password incorrectly.|5. Hit the login button and observe the results|
|-|-|-|-|-|-|
| System | | Create a clickable button with descriptive text inside it that is displayed on the main page of the coffeemaker application. | Create a clickable button with descriptive text inside it displayed on the page followed through the previous flow.  | A page with a text field for entering a username: <br> password:<br>  for the customer or staff login information. | If the values for the required field password have not been entered correctly then the user is not logged in and the user is prompted to enter the value again |
| Consideration | | The button should be displayed middle center of the page. | The button should be displayed middle center of the page. | Required fields <br>User Name: <br> Password: <br> Repeat Password:<br> These fields are required. The password is a 6-20 character field length. The information should exist in the coffee maker system for the customer user to log in. | The fields highlighted are a light red showing the imputed password is incorrect. A message should also be displayed to let the user know that the inputs entered are not valid.|

# WireFrame
[![](https://github.ncsu.edu/engr-csc326-spring2023/csc326-TP-203-1/blob/epkite/user-login-wireframes/images/Log_In_Wireframe.png)
# Design Explanation
Scenario #1 and #2: <br>
The 'Log in' button is centered on the page and is above the 'Create an Account' button, as is industry standard. The Staff and Customer buttons both lead to the same page with slightly different backend code. The customer menu can only order beverages as that is the only functionality they have access to. The Staff can view orders, add ingredients, recipes, and edit the inventory. <br>

Scenario #3 and #4:<br>
The pages start the same as the first two scenarios, the only time it changes is when the user inputs incorrect information and tries to log in. If the user is missing a username or a password the textboxes are highlighted red and a message pops up next to them saying what is missing. The red was chosen to stand out against the blue background. If the username or password is invalid a white message box pops up to tell the user so, which was chosen to standout against the blue background without being as harsh as the red.<br>

We don't currently have a text-to-speech system or a braille version of the website, but we could consider adding that in a future version. Along with that, we considered how the page would look to all major variations of colorblindness, as well as the website being used by the elderly and by younger people who may have trouble reading small text. The font, design, and colors were all chosen to feel welcoming to all users. The pages are also designed with either symmetry in mind, for those shared by staff and customers, or with the look of a classic menu from the early days of the internet as we like the retro look and it makes it feel more personable than a centered list.

# Requirements Assumption
In designing wireframes for these scenarios, we made the usual assumptions a team makes, such as the user understanding English, has the use of a mouse and keyboard to click and type, and that they are a regular or a staff at the shop who wouldn't mind making an account instead of someone passing through who would rather just go through as a guest.<br>

On top of this, we assumed that staff and customers wouldn't need separate log in pages. This simplified our design and having separate ones is unnecessary, given how our code is implemented. We also assumed that there was no need to center all of the menus. We wanted to make the individual menus feel more welcoming than a centered list, but there could be some circumstance in the future that requires they be centered. As of now though, our team stand by the our decision on the design as it makes the pages more welcoming.