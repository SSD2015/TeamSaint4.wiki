### UC1: Vote a project
Main Actor: Voter  
Description: Making a vote for a project 
Preconditions:  
* The voter is authenticated
Postconditions: 
* The vote is recorded
Normal Flow:  
1. The voter selects a project.
2. The voter sees information about the project.
3. The voter votes according to the categories.
4. The system records the vote and indicate success.
Alternative Flow:
*If the username or password is wrong
1. The system denies access and warns the voter

### UC2: Rate a project
Main Actor: Voter  
Description: Rating a project 
Preconditions:  
* The voter is authenticated
Postconditions: 
* The rating is recorded
Normal Flow:  
1. The voter selects a project.
2. The voter sees information about the project.
3. The voter rates according to the criteria.
4. The system records the rate and indicate success.
Alternative Flow:
*If the username or password is wrong
1. The system denies access and warns the voter

### UC3: Rate projects
Main Actor: Voter

In the project's page there will be information about the project and a list of criteria for rating. The voter can rate and submit their ratings. 

### UC4: Vote projects
Main Actor: Voter
In the same page as the rating, there will also be a section for voting. The voter can vote and submit the voting.

### UC5: Create project
Main Actor: eXceed Vote admin
 
The admin goes to the team creation page and fill in the necessary information. 
