
| Use Case Name  | Registering Account |
| ------------- | ------------- |
| Scope  | Ticketing System  |
|Level|user-goal|
|Primary Actor|User/Event-goer|
|Stakeholders and Interests|"- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function"|
|Preconditions|The user wishes to create a new account and all system requirements are functional|
|Success Guarantee|The account is properly registered, information stored into a database, and accessibility for future use|
|Main Success Scenario|"1. User opens the application <br/>2. User clicks on ""Register new account""<br/>3. User enters information including: email and new password<br/>4. System responds the user that a new account has been successfully created<br/>5. User is now prompted to log-in to the application<br/>6. Using new information, user successfully logins into the application"|
|Extensions (Alternate Scenario)|"1a. The application is currently down<br/>1. The user is how option but to wait until the application is back online<br/>2. The developer will be notified of the interference and assist in getting the application back online<br/><br/>2a. The ""Register new account"" button is not currently displayed on the application <br/>    1. The user would again have to wait until the application is fixed <br/>1a. Requires the developer to issue a rollback of the application or fix the bug <br/><br/>3a. The user enters the incorrect information<br/>     1. After entering incorrect information the user would unknowingly go to login with their original email and be denied access<br/>          1a. The user goes back through the registration process with the correct information <br/>          1b. The user attempts to contact the database manager to correct the fix<br/>                 1. The database manager may not have access to overwrite this error<br/><br/>     2. There is already an account under that email address <br/>          1. The user will have to go through the ""reset password"" option to see if they perhaps already have an account<br/>               1a. If the user does not already have account, they may contact support to attempt to correct the error <br/><br/>4a. There is an error in creating the new account <br/>       1. The account already exists<br/>                1a. Refer to (3a)<br/>       2. The application is not responding <br/>                 2. Attempt to refresh the page, and submit another account registration <br/><br/>5a. User is not prompted to log-in to the application<br/>       1. A manual return to the login page will be needed by the user<br/><br/>5b. Application crash <br/>       1. Refresh the page and return to the login page and attempt to login <br/><br/>6a. Login failed <br/>       1. Attempt to login again while making sure you are using the correct username + password <br/>                 1a. If your password is incorrect, go through the proper channels to reset your password<br/>                 1b. If your password that you are entering matches the password used when registering for the account, user  may need to reach out to support to fix the error|
|Special Requirements|1. User must enter a password of at least length (8) with 1 special character <br/>2. User may need to verify account<br/>3. User may need to complete a "human-verification"|

| Use Case Name  | Log In |
| ------------- | ------------- |
| Scope  | Content Cell  |
|Level||
|Primary Actor||
|Stakeholders and Interests||
|Preconditions||
|Success Guarantee||
|Main Success Scenario||
|Extensions (Alternate Scenario)||
|Special Requirements||

| Use Case Name  | Browse Games |
| ------------- | ------------- |
| Scope  | Content Cell  |
|Level||
|Primary Actor||
|Stakeholders and Interests||
|Preconditions||
|Success Guarantee||
|Main Success Scenario||
|Extensions (Alternate Scenario)||
|Special Requirements||

| Use Case Name  | Purchase Ticket |
| ------------- | ------------- |
| Scope  | The pairing of API and our system |
|Level|User-goal|
|Primary Actor|Event-Goers|
|Stakeholders and Interests|- User: Wants to be able to access the event information, purchase tickets, and view events. <br/>- School: Wants a software to accurately display event information, remaining ticket values, and achieve sales <br/>- Developer: Wants the program to be accurate, successful, and properly function|
|Preconditions|Event-Goer will be on the program/website and will have a ticket in their cart|
|Success Guarantee|Event Goer will use the shopify API to purchase the ticket and will then have their receipt in their email|
|Main Success Scenario|1.User clicks the view cart on the website.<br/>2.User clicks check out button and is now using the interface given through shopify<br/>3.User completes transaction through the shopify interface
|
|Extensions (Alternate Scenario)|2a user can back out and continue to peruse tickets and games<br/>2b user can close application and exit the transaction entirely
|
|Special Requirements|There are no special requirements for Event-Goer for this use-case|

| Use Case Name  | Return Ticket |
| ------------- | ------------- |
| Scope  | Content Cell  |
|Level||
|Primary Actor||
|Stakeholders and Interests||
|Preconditions||
|Success Guarantee||
|Main Success Scenario||
|Extensions (Alternate Scenario)||
|Special Requirements||

| Use Case Name  | View Ticket |
| ------------- | ------------- |
| Scope  | Content Cell  |
|Level||
|Primary Actor||
|Stakeholders and Interests||
|Preconditions||
|Success Guarantee||
|Main Success Scenario||
|Extensions (Alternate Scenario)||
|Special Requirements||