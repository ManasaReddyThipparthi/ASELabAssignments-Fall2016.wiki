This web application that call Rest service and connects to Mongo DB and performs CRUD operations like Registering a User, finding a user and providing login for that user, Allowing him to update his password and also to delete his account etc.
## Wire Frames:
### Index Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/IndexPage.PNG]]
 
### Registration Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/RegistrationPage.PNG]]
 
### Registration Success Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/RegistrationSuccessPage.PNG]]
 
### Registration Failure Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/RegistrationFailurePage.PNG]]
 
### Login Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/LoginPage.PNG]]
 
### Login Failure Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/LoginFailurePage.PNG]]
 
### Home Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/HomePage.PNG]]
 
### Update Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/UpdatePage.PNG]]
 
### Update Success Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/UpdateSuccess.PNG]]
 
### Delete Success Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/WireFrames/DeleteSuccess.PNG]]
 
## Web Application Pages:
### Index Page:
This is the index page of the application which contains two buttons “Sign In” and “Sign Up” when clicking on the buttons it will navigate to the Login and Registration pages respectively.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/IndexPage.png]]
 
### Mongo DB Page:
Before there are no documents in the Mongo DB

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10//Documentation/Screenshots/MongoDB.png]]

### Registration Page:
This is the registration page of the application. It contains the fields like First name, Username, Email, Password and Confirm Password after entering the values in these fields it will the data into the Mongo DB.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10//Documentation/Screenshots/RegistrationPage.png]] 

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/RegistrationDataPage.png]]
 
### Registration Success Page:
After the registration is successful it will display a message that the “Registration Successful”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/RegistrationSuccessPage.png]]
 
### Mongo DB Registration Success Page:
This is the MLab page where we can find the user details after successful registration.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/MongoDBRegistration.png]]
  
### Login Page:
This is the Login page of the application which contains two fields namely Username and Password when you enter the values in the fields and click “Sign In” button. It will check the values in the Mongo DB and if the user with the values exists then the login is successful.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/LoginPage.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/LoginDataPage.png]]
 
### Login Failure Page:
If the user data is not matched with any of the values in the Mongo Db then it will display a message that “Login Failure”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/LoginFailurePage.png]]
 
### Mongo DB Data Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/MongoDBRegistration.png]] 

### Home Page:
Once the Login is successful then it will be directed to Home Page where you can find all the users list and also options to update and delete current users account details.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/HomePage.png]]
 
### Update Page:
This is the Update Page of the application which contains a field to change the password. Once you enter the password to be changed and then click “Update” then will update the password in the Mongo DB and directs to Home page showing “Password Updated Successfully”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/UpdatePage.png]] 

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/UpdateDataPage.png]]

### Update Success Page:
Once the password is updated successfully in the Mongo DB it will direct to Home page showing message “Password Updated Successfully”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/UpdateSuccessPage.png]]
 
### Mongo DB Update Success Page:
This is the Mongo DB page where you can find the password has been updated successfully.
 
[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/MongoDBUpdate.png]]

### Delete Page:
Once you click the Remove account then it will delete current account from the Mongo DB.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/HomePage.png]]
 
### Delete Success Page:
Once the user account has been successfully deleted from the Mongo DB it will direct to the Home page stating that “Account Deleted Successfully”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/DeleteSuccess.png]]

### Mongo DB Delete Success Page:
This is the Mongo DB page where you find the user account has been deleted successfully and you cannot find the user details in the documents list.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/MongoDBDelete.png]] 

## Amazon Web services:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/AWS-1.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/AWS-2.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/AWS-3.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/AWS-4.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-10/Documentation/Screenshots/AWS-5.png]]

### AWS Link:

http://manasaaselabassignment10.uipzfyghpc.us-west-2.elasticbeanstalk.com/