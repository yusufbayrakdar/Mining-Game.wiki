## Glossary
* **User:** a registered person whose purpose is to play the game, he/she doesn’t have to register, it is enough to pick a unique name for once so that his/her friends identify him/her. And if he/she wants, he/she can register with Google account and protect the account.
* **The platform:** the product with its whole functionality
* **Admin:** a person whose purpose is to keep the platform intact
* **Application:** a software which provides a user interface to play the game
* **API:** an Application Programming Interface
* **API Application:** a software which provides necessary data to the user interface applications
## Requirements
### 1. Functional Requirements
#### 1.1 User Requirements
##### 1.1.1 Registration and Login
###### 1.1.1.1 Registration
* **1.1.1.1.1** A user shall be able register with their Google account, a unique username or continue by just pick a name. The system will give the user a unique id and identify the user with this id.
###### 1.1.1.2 Login
* **1.1.1.2.1**  Registered users log in with Google account or the unique id is saved in computer the system identify and let the user log in.
##### 1.1.2 Add a Friend and Invite a Player
###### 1.1.2.1 Add a friend
* **1.1.2.1.1** The user can send a request to add a friend with his/her username
###### 1.1.2.2 Add a friend
* **1.1.2.2.1** The user can see all available players and pick a player to invite to the game.
* **1.1.2.2.2** The user can search a user among all players
##### 1.1.3 Add a Friend and Invite a Player
###### 1.1.3.1 Username
* **1.1.3.1.1** Username of a registered user shall be able to seen from the profile of the user.
###### 1.1.3.2 Rank in the game
* **1.1.3.1.1** Registered users shall be able to see the rank of themselves or other users in the
  game in terms of the percentage of wins.
###### 1.1.3.3 Avatar
* **1.1.3.3.1** A registered user shall have an avatar.
* **1.1.3.3.1** Registered users shall be able to change their own avatars.
#### 1.2 System Requirements
##### 1.2.1 Level Determination
###### 1.2.1.1 The ranks are silver, gold, platinium, diamond, master, and challenger. All users begin with silver and users gain league points with wins and lose league points with lose. User reaching 100 points deserve the upward rank and users drop the minus points deserve downward rank.
##### 1.2.2 Admin
###### 1.2.2.1 The system shall have some admins who are responsible of reports.
###### 1.2.2.2 An admin shall evaluate the report that come from the users.
###### 1.2.2.3 An admin shall delete the racist or insultive contents that was reported by the users.
### 2. Nonfunctional Requirements
#### 2.1 Availability Requirements
##### 2.1.1 The platform and the materials should be accessible at any time, from anywhere.
#### 2.2 Portability Requirements
##### 2.2.1 API
###### 2.2.1.1 The API Application shall be deployable on a remote and manually configurable remote server.
###### 2.2.1.1 The API Application should be deployed to Amazon EC2 or DigitalOcean remote server.
#### 2.3 Performance Requirements
##### 2.3.1 The system should respond to any request in 5 seconds at most.
#### 2.4 Security Requirements
##### 2.4.1 Encryption
###### 2.4.1.1 The system should encrypt the traffic by using HTTPS.
##### 2.4.2 Password
###### 2.4.2.1 The system should force the users to pick at least six characters long password.
#### 2.5 Privacy Requirements
##### 2.5.1 The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms shall be respected and considered.
#### 2.6 Standards
##### 2.6.1 The implementation of this system shall follow the standards introduced by the World Wide Web Consortium (W3C).