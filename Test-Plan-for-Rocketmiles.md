### How would you tackle a task of coming up with the test strategy for a full-blown product like Rocketmiles?

I am going to take the approach of how I would have created a test strategy from the early stages of planning and development to actual execution and product going live. In a realistic scenario the test plan and strategies are designed and developed in the early stages of SDLC.

# My Test Plan/Strategies for Rocketmiles

I have broken my Test Plan into stages as each stage listed below usually occurs at different times in SDLC in my opinion. Some stages of the test plan reoccur throughout SDLC as well. Note that these stages are in no way in a perfect order. 

Overview:
* Stage 1: Preparation
* Stage 2: Early Stages of Test Automation 
* Stage 3: Unit Testing
* Stage 4: Functionality Testing
* Stage 5: User Based interface Testing
* Stage 6: Configuration Testing
* Stage 7: Stable Test Automation 
* Stage 8: Performance/Load Testing
* Stage 9: Security Testing 
* Stage 10: Defects/Bugs resolved
* Stage 11: Deployment/Update Testing
* Stage 12: Beta Testing
* Stage 13: Go live smoke Testing  
* Stage 14: Regression and test metrics/results
* Stage 15: Reflection 


## Stage 1: Preparation

One of the first stages of SDLC is planning. At this stage the requirements are gathered and the full project scope is shared by the business and leads. As a quality engineer, at this stage it’s my job to fully understand the requirements and expectations of the product itself (in this case Rocket Miles). I need to understand all the tech and systems behind rocketmiles and user/client facing as well. 

* Step 1: Understand both backend and user facing of Rocketmiles product.
* Step 2: Convert business requirements into test cases for future use.
* Step 3: Convert technical requirements into test cases for future use.
* Step 4: Verify test cases are valid with business and tech folks.
* Step 5: Create a Game Plan for testing Rocketmiles (Essentially what this is).
  


## Stage 2: Early Stages of Test Automation 

After the preparation stage I should now have an overall idea of the Rocketmiles product from both business and tech standpoint. 

### Some assumptions I am making on Rocketmiles:
1.	The data on the backend of Rocketmiles mostly consist of REST API’s. These API mostly consist of Get Requests to third party endpoints to fetch hotel booking information
2.	If a rocketmiles user books a hotel through rocketmiles then a Post or Put call is made to the third party to verify and confirm user is booking hotel. As well as calling Delete API when user decides to cancel the booking they previously made.
3.	Rockmiles own API’s which probably fetches data from users entering information on Rocketmiles pages like account information and data stored in database.
4.	 Stored Procedure calls to read and write from and to Rocketmiles database
5.	The front end of Rocketmiles consist of an interactive angular webapp which essentially outputs the results from API calls made to third party to display hotels and booking details. As well as different forms to enter personal/choice-based information that get stored in Rocketmiles database or to make calls to third party API’s to retrieve specification information on bookings.
6.	There is also mobile app version of Rocketmiles on both IOS and Android which behave similarly to the webapp


Since I believe the core of Rocketmiles is the hotel/booking data it fetches from third party API’s and its own, it’s going to be important to build out an automation suite that specifically tests these endpoints.  

* Step 1: Do my research and see what tools would best fit the need for creating this automation suite. For example: postman, SoapUI, katalon or even build my own tool in house. 
* Step 2: Demo tool to team and leads and receive feedback.
* Step 3: Start building the foundation of the automation suite. Helper methods, configurations, test tables/data, etc.
* Step 4: Test early MVP version of automation suite with few sample API and try to get a few tests to run and pass as expected.
* Step 5: Share code base with developers to get some insight to maybe improve code or fix bugs.
* Step 6: Start brainstorming what the finished automation suite should look like and what goals need to bet set to get there.

I would most likely build something in house to have full control of the framework.
Ideally the above case should handle some of the heavy backend testing and now need to start thinking about how to test the frontend and setup some automation suite for that as well.
 
* Step 1: Do my research and see what tools would best fit the need for creating this UI automation suite. For example: selenium, TestComplete, Applitools, Saucelab  
* Step 2: Demo tool to team and leads and receive feedback.
* Step 3: Start building the foundation of the automation suite. Helper methods possibly for selenium, configurations, possibly setting up selenium grid or some cluster environment with different browsers on mac, windows, mobile, etc.
* Step 4: Test early MVP version of automation suite with few of Rocketmiles pages 
* Step 5: Share code base with developers to get some insight to maybe improve code or fix bugs.
* Step 6: Start brainstorming what the finished automation suite should look like and what goals need to bet set to get there.
 
I would most likely build something upon Selenium with protractor integrated to test the full UI features of the angular app. Have my solution running on Selenium grid with all its different environments or Saucelab. 

Ideally the test cases written in Stage 1 should be converted into integration and UI tests. 



### In regards to your question, “How you’d approach UI Testing vs API Testing?”

I would treat both of these as two different sides of the testing spectrum as show by idea that I would build out a separate automation suite for each case. API Testing should handle more data and endpoint related testing. For example, when my header contains the following in a Get request I am expected this data to be retrieved with these fields and this type of json format. As well as when I hit this endpoint I shouldn’t receive a 401 unauthorized error. UI Testing will cover more test scenarios around how data is displayed to the user. For example is the data readable, did data get displayed, can user navigate through the data and site.  Our Automation frameworks should also be smart enough to fetch the data from the API's Rocketmiles uses and validate if the informations displayed in UI is accurate.


 







## Stage 3: Unit Testing
  
At this stage there be some of the core(foundation) code base written for Rocketmiles. Important to start writing unit stages at this early stage to have good test coverage. It’s a good habit to start early as it’s never easy to find motive at a later stage when the code base is exponentially larger. These units test should incorporate the AAA method. Arrange the data and variables needed for the test (Usually the parameters for the method under test), Act which calls the method under test and Assert which will verify the actual and expected data.

Another important thing to keep in mind when unit testing is isolation. We need to make sure our unit tests aren’t calling methods or functions outside that code. In this case we most likely have to create Mock classes or make use of fakes to follow proper isolation.

We can also follow the TDD approach but that has its own challenges.

Also its important to find a way to showcase the test coverage to the developers and rest of team to know how much coverage we actually have up to this point. As well as implement these unit tests to run part of the build as each unit test should ideally only take milliseconds to run. 


## Stage 4: Functionality Testing

At this point we can start running our test cases written in Stage 1 to verify the functionality of Rocketmiles product. 

For example:
* 	Testing outgoing, internal links takes user to appropriate destination based on business requirements. For example, when a user search for “properties and earn rewards” should take them to new page with hotel listing based on your search criteria 
* 	Testing forms are working as expected. User is required to fill in certain mandatory fields as stated in business requirements 
* 	Testing Cookies like login credentials are asked when cookies are deleted 
* 	HTML and CSS is readable and follows standard compliances
* 	In general testing the overall business workflow









## Stage 5: User Based interface Testing

This will test that our graphic user interface meets our specifications.

For example:

* 	Testing different screen resolutions of rocketmiles site 
* 	Testing all the devices that rocketmiles is user facing like web and mobile 
* 	Testing buttons, layouts, fonts, icons

I implemented something called Applitools into our automated UI testing suite which is a AI powered monitoring tool which can catch changes that a actually human would grab and ignore minor pixel changes or according to your own configurations. Something I would possibly look into for Rocketmiles product. 

## Stage 6: Configuration Testing

For this we need to test different browser configurations, OS configuration and even database configuration works with rocketmiles.

For example, let’s say a new version of chrome browser came out. It’s our job to make that Rocketmiles site runs the same on this chrome version and the previous one. Otherwise, possible those using new chrome version may have issues accessing or navigating site.


## Stage 7: Stable Test Automation

Throughout the last few stages I would have spent some time cleaning up and polishing the code for both frontend and backend automation suites. Ideally all I should be doing now is continuously adding test cases to the test suite and increase coverage.     

## Stage 8: Performance/Load Testing

Here we need to see how well Rocketmiles site hold up to heavy load/traffic. Essentially, we want to perform a form of stress testing to see how much requests and users Rocketmiles could possibly handle.

For example:
* 	We can test performance of Rocketmiles by increasing the volume of data it has to fetch from the database.
* 	We can also see how it handles traffic when a substantial amount of users access Rocketmiles site during a small time interval (stress testing)
* 	Effect of increase/decreasing resource allocated to Rocketmiles 
* 	Calling a large Get request API or Post API with substantial amount of data

## Stage 9: Security Testing

Here we want to test real life security issues and make sure Rockmiles data is protect especially user’s information as they have credit card and personal information entered.

For example:
* 	We can start with simple tests like making sure only authorized users have access to certain page of Rocketmiles.
* 	After a certain user logins into Rocketmiles account, the session should be killed automatically after a prolonged user inactivity
* 	Sql injection testing to make sure confidential Rocketmiles information can’t be pulled from databases.

## Stage 10: Defects/Bugs resolved

At this point we should verify all bugs and defects found have been resolved and fixed. In most cases big bug fixes are most likely found and fixed on the go. However, there is always a few lingering bugs that are left to fix towards the end of development as these bugs usually had little to no impact to the solution building or causing any blockers to development

## Stage 11: Deployment/Update Testing

Now we want to make sure that even if we deployed a new version of Rocketmiles with some new features possibly that the build gets updated and code base is updated. Ideally here we want to make sure that after Rocketmiles goes live we are able to make updates and enhancements without any repercussions.

## Stage 12: Beta Testing

At this point we test entire Rocketmiles application again before final release to go live.
Beta testing usually a team effort but as the QA on the team it would be my job to allocate who tests what and have predefined testcases for them to verify against. Ideally it would be great to test application with actual real users who has no idea about the backend or frontend to mimic a real life scenario.




## Stage 13: Go live smoke Testing  

Rocketmiles has just gone live!!! We just want to run some real quick tests to make sure Rocketmiles doesn’t have any major issues that you would most likely catch with some smoke tests. Usually the robust automation suites at this point should be able to catch any issues but smoke test allows us to double check and make sure the environment is stable.


## Stage 14: Regression and test metrics/results 

Rocketmiles has been live for a while now without any issues. We want to make sure all our automated suites are running regularly on a scheduled job. As well as have some test metrics and results monitoring tool setup for quick investigations into possible broken/failed tests.  

## Stage 15: Reflection

I believe its always important to reflect on the finished product. Go through what went well and what didn’t. This reflection process helps you gain insight on your strengths and weaknesses to improve and be a better QA on the next project you work on. As a quality engineer it’s important to understand we all make mistakes but that’s how you learn.  As the saying goes “If you have never failed, you have never lived”. 









 

