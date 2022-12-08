
| Use Case Name  | Account Registration|
| ------------- | ------------- |
| Scope  | Ticketing System  |
|Level|user-goal|
|Primary Actor|User/Event-goer|
|Stakeholders and Interests|"- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function"|
|Preconditions|The user wishes to create a new account and all system requirements are functional|
|Success Guarantee|The account is properly registered, information stored into a database, and accessibility for future use|
|Main Success Scenario|"1. User clicks on “Register” <br/>2.  User is redirected to the registration form""<br/>3. User enters information including: Name, Username, Password, filling the password attributes<br/>4. User submits the application<br/>5. System returns user to home page<br/>|
|Extensions (Alternate Scenario)|3a. User does not fill the password requirements<br/>
1. The system will let the user know if they have filled the requirements yet by changing the requirements to green.<br/>
a. 15 characters<br/>
b. One upper case<br/>
c. One lower<br/>
d. Number<br/>
Special Character<br/>
2. Repeat step 3<br/>|
|Special Requirements|1. User enters a valid password that fulfills password requirements shown on screen|

| Use Case Name         | Log In                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Scope                 | login page                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Level                 | user-goal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Primary Actor         | User / Event-Goer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Stakeholders          | User: The user who wants to sign in to the application School: CofC wants to be able for users to successfully login Developers: Making sure that their application works                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Preconditions         | The user has opened the application and is looking to login to the page                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Success Guarantee     | The user has logged in and can now properly access the page                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Main Success Scenario | 1. User opens application 2. User types in their username and password  3. User is now granted access to the application                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Extensions            | 1a. The application is currently down     1. The user will have to wait until the application is back online  2a. The user has forgotten their password     1. The user must have the application send a reset password link to reset their password 2b. The user has forgotten their username    1. The user will have to click "forgot username", enter their email and reset their password   3a. The user is not granted access into the application    1. The user possibly entered the wrong username and password        1a. The user will have to go back to the login page and enter the correct information     2. The application does not open to the main page        2a. For some reason the application is broken and the user will have to wait until the bug is fixed  |
| Special Requirements  | 1. The user has to enter their proper username and password                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

| Use Case Name  | Browse Games |
| ------------- | ------------- |
| Scope  | Main Page  |
|Level|user-goal|
|Primary Actor|Event-Goer|
|Stakeholders and Interests|- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function|
|Preconditions| Event-Goer has logged in and is ready to browse|
|Success Guarantee|The user scrolls through the games on display and finds the information they need|
|Main Success Scenario|1.User sees the games on display <br/> 2. User scrolls up or down to see more games|
|Extensions (Alternate Scenario)|1a. User clicks on a game to see more information about the game|
|Special Requirements|User must have the hardware necessary to scroll|

| Use Case Name  | Add to Cart |
| ------------- | ------------- |
| Scope  | The Cart and Main Page |
|Level|User-goal|
|Primary Actor|Event-Goers|
|Stakeholders and Interests|- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function|
|Preconditions|Event-Goer will have browsed games and seen one they would like to select|
|Success Guarantee|Event-Goer will have added a ticket to their cart |
|Main Success Scenario|1..User clicks the add button under a game<br/>2.The ticket is added to the cart|
|Extensions (Alternate Scenario)|3a  If the user wants to take out the ticket they do from the cart page|
|Special Requirements|There are no special requirements for Event-Goer for this use-case|

| Use Case Name  | Purchase Ticket |
| ------------- | ------------- |
| Scope  | The Cart and Payment Page |
|Level|User-goal|
|Primary Actor|Event-Goers|
|Stakeholders and Interests|- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function|
|Preconditions|Event-Goer will be on the program/website and will have a ticket in their cart|
|Success Guarantee|Event Goer will enter in their |
|Main Success Scenario|1.User clicks the view cart on the website.<br/>2.User clicks check out button and is now on the payment page<br/>3.User completes transaction by entering in their card information and pressing Pay|
|Extensions (Alternate Scenario)|2a user can back out and continue to peruse tickets and games<br/>2b user can close application and exit the transaction entirely|
|Special Requirements|The user must enter a valid email to achieve the main success scenario|

