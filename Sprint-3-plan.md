## Summary
In preparation for sprint three, all five members met in the UGL to discuss what we wanted to focus on for sprint 3. This sprint will focus on firebase integration. All budget information and user authentication will be saved in firebase. The backend of our app will handle the mathematic calculations for the overall budget circle and the budget categories. We will implement a way for users to register and log into their account so they can access their budget information. Lastly, the articles page will dynamically show relevant articles depending on how much of the current users budget is remaining.


## Plan
* Add user authorization
  * New users can register an account with an email and a password with certain constraints
  * Users can log in if the information matches with firebase
  * Users can request to change their password
* Make expenses and budget categories information save to Firebase for the current user
* Request those information to display on the front end of the application in their respective locations
* Use the backend of the application to calculate the remaining budget for each category and overall budget
* Create a modal that displays when the remaining budget is less than a certain amount
* Certain articles and tips will display on top when specific budget categories are less than a certain amount