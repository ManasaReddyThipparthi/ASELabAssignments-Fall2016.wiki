This is an application developed using Ionic framework which has Registration and Login functionalities. It has ionic plugins like firebase plugin for login and registration OAuth plugin for facebook login, Bar code scanner plugin which scan s a particular product and gives the product id and Speech Recognition plugin which converts text- to-speech and speech-to-text.

## Wire Frames:

### Login Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/Login.PNG]]

### Login Failure Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/LoginFailure1.PNG]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/LoginFailure2.PNG]]
 
[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/LoginFailure3.PNG]]
 
### Registration Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/Registration.PNG]]

### Registration Success Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/RegistrationSuccess.PNG]]

### Registration Failure Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/RegistrationFailure.PNG]]
 
### Welcome Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/Welcome.PNG]]

### Speech Recognition Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/SpeechFun.PNG]]

### Speech to Text Conversion Page:	

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/SpeechFun2.PNG]]

### Text to Speech Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/SpeechFun1.PNG]]
 
### Barcode Scanner Page:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/Scanner.PNG]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/WireFrames/Scanner1.PNG]]
	
## Web Application Pages:

### Login Page:
This is the Login page of the Web Application. This page contains two text fields to enter Username and Password. If you enter valid credentials and then click “Login” button it will direct to the Home page. It uses firebase ionic plugin to validate the credentials. If you click on Register Link it will direct to the Registration page.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/Login.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/LoginData.png]]

### Facebook Login Page:
This uses OAuth ionic plugin we can login to the apllication by using facebook login. By clicking on loginin with facebbok it will direct to facebook login page where you can enter your facebook login credentials and login to the welcome page.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/FacebookLogin.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/FacebookData.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/FacebookHome.png]]

### Login Failure Page:
If you enter Invalid credentials and try to login It will direct to the Login Page and Display a message stating that the credentials are invalid. The failure can be due to wrong password or due to incorrect email format etc.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/LoginFailure1.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/LoginFailure2.png]]
 
[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/LoginFailure3.png]]
 
### Registration Page:
If you are logging in for the first time if you click on register link in the Login Page it will get directed to the Registration Page. You have all your basic details and then click “Register”. If you want to cancel the Registration then click on “Cancel” lick which will direct to the Login Page. This uses firebase plugin to register the email id. If already the email is registered it will show the error message.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/Registration.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/RegistrationData.png]]

### Registration Success page:
If you enter all the details and if there is no email in the firebase list then the registration is done successfully. It will direct to the Registration Page and display a message stating that the “Registration Successful”. 

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/RegistrationSuccess.png]] 

### Registration Failure Page:
If any user with the email already has registered then your registration could not be done. It then directs to the Registration Page and display a message stating the “email already registered”.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/RegistrationFailure.png]]

### Home page:
The Welcome page contains the list of functionalities provided in this application they are barcode scanning and speech recognition which are ionic plugins.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/Welcome.png]] 

### Speech Recognition page:
This page contains the functionality to convert from text-to-speech and speech-to-text. Enter the text in let me speak field and press the speak button you can hear the text you have entered. If you to convert speech to text click record button it will start recording and display the result.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/SpeechFun.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/SpeechFunSpeak.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/SpeechFunRecord.png]]

### Barcode Scanner page:
This page scans the product and displays its particular product id. To scan the product click and scan now then you can scan your product it will be processed and displays the product you have scanned and its id in the result page.

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/BarCodeScanner.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/BarCodeScannerImage.png]]

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/BarCodeScannerResult.png]]
 
## Y-Slow:

### Y-Slow Home:
 
[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/YSlowHome.png]]

### Y-Slow Grade:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/YSlowGrade.png]] 

### Y-Slow Components:
 
[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/YSlowComponents.png]]

### Y-Slow Statistics:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/Screenshots/YSlowStatistics.png]]

## Test Cases:

### Karma Connection:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/TestCases/karma.PNG]]

### Success Test Case:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/TestCases/SuccessTestCase.PNG]]

### Failure Test Case:

[[https://github.com/ManasaReddyThipparthi/ASELabAssignments-Fall2016/blob/master/LabAssignment-7/Documentation/TestCases/FailureTestCase.PNG]]
