### UC1: Vote a project
Main Actor: Voter  
Description: Making a vote for a project 

Preconditions:  
* The voter is authenticated

Postconditions: 
* The vote is recorded

Normal Flow:  
The voter selects a project.
The voter sees information about the project.
The voter votes according to the categories.
The system records the vote and indicate success.

Alternative Flow:
*If the username or password is wrong,
the system denies access and warns the voter.

### UC2: Rate a project
Main Actor: Voter  

Description: Rating a project 

Preconditions:  
* The voter is authenticated

Postconditions: 
* The rating is recorded

Normal Flow:  
The voter selects a project.
The voter sees information about the project.
The voter rates according to the criteria.
The system records the rate and indicate success.

Alternative Flow:
*If the username or password is wrong,
the system denies access and warns the voter.

### UC3: Edit rating
Main Actor: Voter

Description: The voter wants to submit a new rating.

Preconditions:  
* The voter has made a rating

Postconditions: 
* The new rating is recorded

Normal Flow:
The voter goes to the project page they want to edit the rating. The voter select the criteria and make a new rating. The system updates the new rating once the voter click submits.

### UC4: Edit voting
Main Actor: Voter

Description: The voter wants to make a new vote.

Preconditions:  
* The voter has made a vote

Postconditions: 
* The new vote is recorded

Normal Flow:
The voter goes to the project page they want to edit the voting. The voter select the category and make a new vote. The system updates the new vote once the voter click submits.

### UC5: Create project
Main Actor: eXceed Vote admin 
 
Precondition: Is an admin and is able to access the admin page 

The admin goes to the add project page and fill in the necessary information. The admin clicks submit and the system records the information. The system generate a link to the project page in the main page.

### UC6: Create criteria or category
Main Actor: eXceed Vote admin 

Precondition: Is an admin and is able to access the admin page

The admin goes to the criteria or category page and fill in a name. The admin clicks submit. The system records and generate a criteria or category section in every project pages.

### UC7: View the result
Main Actor: eXceed Vote admin 

Precondition: Is an admin and is able to access the admin page

The admin goes to the result page. The result is organized by team.

### UC8: Create account
Main Actor: eXceed Vote admin
 
Precondition: Is an admin and is able to access the admin page

The admin goes to the account page. Admin input a username and a password. The admin clicks submit and the system create a new account. 

### UC9: Viewing log
Main Actor: eXceed Vote admin 
Precondition:  
* There has been at least one voter than has authenticated, voted, and rated.  
* Is an admin is able to access the admin page  

The system keeps record of logins, votes, and rates. The admin can select and view a log at any time. 

### UC10: Edit a project 

Main Actor: Voter 
 
Precondition: The admin has created a project 

The voter selects the project they want to edit. The voter goes to the project page and press the edit button. The voter configure the information of the project. Voter saves the change and system updates the project.