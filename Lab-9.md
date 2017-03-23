### **ASE LAB ASSIGNMENT - 9**

***

Name:     Sampath Gattu<br/>
Class Id: 26

***

**Question**<br/>
Using Node.js Express Framework, complete the following tasks.<br/>

Create a Private REST service that is Mashup of at least two public REST services.<br/>
Use this private web service in your web/mobile/hybrid application<br/>
Try to use a different web service and create some good use case<br/>
Application should have good UI/UX.<br/>


***

**<u>API's Used:</u>**<br/>
Flickr Image Search,Face++

**<u>Softwares/Tools Used</u>**<br/>
WebStorm,HTML,CSS,AngularJS,BootStrap,NodeJS

**<u>Application Description:</u><br/>**
Initially this application contains a home page where the user has to login.

* Index Page
![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/Index.JPG)

* On clicking Login button the user is redirected to Login page.
* The User can Login by giving UserName and Password from where he will be redirected to Home Page.

* Login Page
![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/Login.JPG)

* On clicking Facebook button in login page, the Facebook login page will pop-up to the user where he has to enter email id and password for successful login.
![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/Facebook%20Login.JPG)

* In the Login Page on clicking Google Plus button, the google login page will pop-up to the user where he has to enter email id and password for successful login and it asks to allow for basic information from google plus.
![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/google%2B.JPG)

**<u>Mashup Application:</u><br/>**
Once the user is logged in successfully he will be redirected to home page.
![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/home.JPG)

* The two API's that are used here to perform Mashup are Face++ and Flickr Image Search API.
* First, the user text input is passed to Flickr Image Search API and image is fetched. For example, if user gives "Donald Trump" as input, it fetches the image from the text.
* Next, the data is sent to Face++ API, where the image is taken and age and gender is calculated.

![](https://github.com/sampath1619/Spring-ASE-2017/blob/master/LAB%209/Documentation/Images/Mashup.JPG)




