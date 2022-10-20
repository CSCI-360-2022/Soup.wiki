Misuse case name: Denial of Service<br>
Summary: A Bad Actor attempts to attack the log in system by using a script to log into our system repeatedly thus depleting our server resources and becoming a denial of service to other actors.<br>
Author: Catherine Perry<br>
Preconditions: Bad Actor is on website<br>
Basic path: 1) Bad Actor navigates to log in page<br>
&emsp; &emsp; &emsp; &emsp; 2) Bad Actor attempts to DDoS our page using the log in page<br>
&emsp; &emsp; &emsp; &emsp;  3) Our system mitigates this by buffering log in attempts with a reCAPTCHA, a captcha service provided by Google<br>
Alternative paths: 1) Bad Actor backs out before attacking



Misuse case name: Misread Information<br>
Summary: An Actor misreads the date and thus doesn't plan their day correctly. Mitigated by large and easy to read text.<br>
Author: Catherine Perry<br>
Preconditions: Misuser is on the page<br>
Basic path: 1) While browsing the user misreads the time or date of the game<br>
&emsp; &emsp; &emsp; &emsp; 2) Our system will mitigate this by using fonts that are easy to read and have contrast with the background<br>
