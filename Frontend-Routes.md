# Frontend Routes

## Splash Page 
`/`
* The landing page for all new users 

## Sign Up Modal 
`/signup`
* Users can add new credentials to create a new user, or log in as a guest user

## Login Modal 
`/login`
* Users can enter valid credentials to log in, or log in as a guest user 

## Home Page 
`/home`
* Users are redirected here after logging in, and when clicking the logo in the navbar 
* Users can explore different categories to find projects they are interested in 
* Users can explore community questions and help others with their works in progress 

## Project Pages 
`/project`
* Users are directed to single project pages when selecting a project
* This page renders project photos, and the details of the project
* Beneath the project information, users can ask and answer questions about the project if they are logged in

## Add Project Modal
`/project/new`
* Users can create a new project, and add pictures, descriptions, instructions, categories, and tags if they are logged in 

## Edit Project Modal 
`/project/:projectId/edit`
* Users can select projects they have posted to edit, or delete

## Search Page 
`/search/:query`
* Users can input a query for titles of projects, as well as filter through the project categories and tags 

## User Profile Page 
`/profile`
* Users can see their information listed here, and can choose to edit their information or delete their account 

## Favorites 
`/favorites`
* Users will find all their favorites projects here, where they can choose to unfavorite projects
