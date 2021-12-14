# Users
## Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Login 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page: **_(will use modal pop up not page log in!)_**
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
* When I enter invalid data on the log in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup` and login modals to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the signup or login modals: 
  * I can click on a Demo User button to log me in and allow me access as a normal user.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to the splash page.


# Projects 
## Create Project 
* As a logged in user, I want to be able to create a new project
* While I am on the `/projects/new` modal, I want to be able to ass details about my new project, including:
  * Title of project 
  * Category
  * Photos 
  * Tags
  * Description 
* When I enter invalid data on the sign-up form I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

## Select Project 
* As an unregistered or logged in user, I would like to be able to select a project and be taken to its description page
* When on the `/projects/:projectId` page, I would like to see:
  * The information about that project 
  * The comments past users have made about this project 
  * The questions past users have asked about this project 
  * The answers to the questions on this project 

## Search Projects 
* As an unregistered of logged in user, I would like to be able to search the website database for projects based on key words
* I would like to be able to filter my searches based on categories and tags 
* I would like the `/search:query` page to populate all projects that match my query  

## Edit Project 
* As a logged in user, I would like to be able to edit the details of the projects I have created 
* When on the `/projects/:projectId/edit` modal, I would like to be able to alter the details of my project
* When on the edit modal, I would also like to option to delete my project 

## Delete Project 
* As a logged in user, I would like to be able to delete projects I have created 
* When on the project page, I would like to delete the project and be redirected back to the home page 


# Questions 
## Create Questions 
* As a logged in user, I would like to be able to ask questions about projects that I have selected 
* When on the `/projects/:projectId` page, I would like to be able to click a button to render a modal to ask a question
  * I would like the modal to notify me when I have made an invalid entry, and repopulate the form with my valid entries
* I would like to see my questions populate along with other questions and answers users have made about the specific project 

## Edit Questions 
* As a logged in user, I would like to be able to edit a question I've made on the `/projects/:projectId/:questionId` route
* I would like a nicely styled modal to render with the question information that I am able to edit
* I would like the option to delete my question from the edit question modal 

## Delete Questions 
* As a logged in user, I would like to be able to delete a question I have made 
* When on the project page, I would like to option to delete questions I have made on that project 


# Answers 
## Create Answers
* As a logged in user, I would like to be able to answer questions about projects that I have selected 
* When on the `/projects/:projectId` page, I would like to be able to answer a question about that project 
* I would like to see my answers populate along with other questions and answers users have made about the specific project

## Edit Answers
* As a logged in user, I would like to be able to edit an answer I've made on the `/projects/:projectId/:questionId` route
* I would like a nicely styled modal to render with the answer information that I am able to edit
* I would like the option to delete my answer from the edit answer modal 

## Delete Answers 
* As a logged in user, I would like to be able to delete an answer I have made 
* When on the project page, I would like to option to delete answers I have made on that project 


# Comments
## Create Comments
* As a logged in user, I would like to be able to comment on projects that I have selected 
* When on the `/projects/:projectId` page, I would like to be able to make a comment about that project 
* I would like to see my comments populate along with other comments users have made about the specific project

## Edit Comments
* As a logged in user, I would like to be able to edit a comment I've made on the `/projects/:projectId/:commentId` route
* I would like a nicely styled modal to render with the comment information that I am able to edit
* I would like the option to delete my comment from the edit comment modal 

## Delete Comments
* As a logged in user, I would like to be able to delete a comment I have made 
* When on the project page, I would like to option to delete comments I have made on that project


# Favorites 
## Create Favorites 
* As a logged in user, I would like to be able to favorite a project that I like 
* I would like my favorites to be populated in my `/favorites` page 

## Delete Favorites 
* As a logged in user, I would like to be able to delete a favorite from my favorites page 
* When on my `/favorites` page, I would like to option to delete favorites 
