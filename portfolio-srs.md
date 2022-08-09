### php class project
### ## title: portfolio (personal CV)
### ## group members: Abeda Danish & Anis Moradi



1.1	## Purpose:   
Portfolio system is intended to help the user to share all his/her activates, background and their works related to their major and profession.
This document is meant to delineate the features of portfolio, so as to serve a software validation document for the prospective client.
1.2	## Scope:  
I describe what features are in the scope of the software and what are not in the scope of the software to be developed.  In Scope:  
a.	Managing and displaying the activities of the user, which would include maintaining her/his projects which he/she had worked on till now, and also the course which he/ she had studied till now.  
1.3	Definitions, Acronyms, and Abbreviations:  Acronyms and ## Abbreviations:   
a.	SRS: Software Requirements Specification.  
b.	WWW: World Wide Web.  
c.	GUI: Graphical User Interface
d.	Portfolio: A connection of financial investment or a flat case used for carrying loose sheets of paper or a combination of investments or samples of completed works. 
but in here I mean educational achievements.  
1.5	## Overview:  
The rest of this SRS is organized as follows: Section 2 gives an overall description of the software. It gives what level of proficiency is expected of the user, some general constraints while making the software and some assumptions and dependencies that are assumed. Section 3 gives specific requirements which the software is expected to deliver. Functional requirements are given by various use cases. Some performance requirements and design constraints are also given. Section 4 gives some possible future extensions of the system. Finally the appendices in Section 5 describe respectively the formula for ROI calculation for shares and user screen.  
  
  
## 2.1	Product Perspective:  
Portfolio is aimed toward a person who want to share all has  investments in stock market and banks, and so needs software assistance for book keeping and computations regarding the investments. PIMS should be user-friendly, ‘quick to learn’ and reliable software for the above purpose.  
  
This intended to be a stand-alone product and should not depend on the availability of other software. It should run on both UNIX and Windows based platform.  ## ## product funtions
### Class of use case  
Use cases related to system authorization
Use cases related to portfolios 
Use cases related to system 
## Use cases
 Login
Change password
Create portfolio
Edit profile
Delete portfolio
Add new user
Edit user
##  Description of use cases 
Login into portfolio
Change system password 
Create a new portfolio
Edit an existing post or project
edit an existing post or project  
add a new user in a given portfolio  
edit the credential of an existing
2.3	## User Characteristics:  
a.	The user should be familiar with the usage Portfolio.  
b.	The user should know the details of a transaction. 
2.4	## Principal Actors:  
The two principal actors in portfolio are “user” and “system”.  
2.5	## General Constraints:  
  
a.	For full working portfolio system requires Internet connection.  
b.	Portfolio is single-user software.  
2.6	## Assumptions and Dependencies:  
a.	Full working of PS (portfolio system) is dependent on the availability of Internet connection.  
 ### Installation  
Primary Actor:#  User  
# 	      Pre-Condition: 	Internet 	connection 	available.       
## Main Scenario:   
 
1.	System asks the user for the home directory in which all the working files will be created. User is also asked for the initial login and password.  
2.	User specifies the home directory and login/password.  
3.	System creates the working files in the specified home directory.   
## Working files contain:  
a.	Authorization information.  
b.	List of project and course names.  
c.	Current share projects. 
Use cases related to system authorization:  
## Use Case 2: Login  
      Primary Actor: User       Pre Condition:  
     Main Scenario:   
1.	Start the application. User prompted for login and password.   
2.	User gives the login and password.  
3.	System does authentication.  
4.	Main screen is displayed.          Alternate Scenario:  
  	  	4(a). Authorization fails  
    	       4(a). Prompt the user that he typed the wrong password    	 	 4(b). Allow him/her to re-enter the password.  
  
##   	Use Case 3: Change Password  
Primary Actor: User       Pre 
Condition: User logged in        Main Scenario:   
1.	User initiates the password change command.  
2.	User is prompted for old password, new password and confirm new password. 
3.	New password and confirm new password do not match.  
4	Allow him to re-enter the attributes.  
 ##  
## Use cases related to portfolios:  
## Use Case 4: Create Portfolio           Primary Actor: User  
        Pre-Condition: User logged in.          Main Scenario:   
1.	User initiates the “create portfolio” functionality.  
2.	System asks the user for the project or course name.  
3.	User enters the project or course name.  
4.	An empty portfolio is created.  	            Alternate Scenario:  
 	  	 Portfolio with the same name exists.  
1.	System asks the user for a different name.  
2.	User enters a different name.  
3.	Empty portfolio gets created.  
  
 	4(b). Portfolio with the same new name exists.  
       4(b). Renaming fails, the error message is displayed.  
 ##  
## Use Case 6: Delete portfolio.  Primary Actor: User  Pre condition: User logged in. Main Scenario:   
1.	User initiates the ”delete post about project or course” functionality.  
2.	The portfolio is deleted. 
4.## 	Future Extensions:  
a. Portfolio is intended to be a single user software. A possible future extension would be to make it multi user.




  





 


 




