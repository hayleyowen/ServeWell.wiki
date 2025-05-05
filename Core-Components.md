# Church Creation: 
1. Enables users to register their church with all required details, ensuring a smooth onboarding process.
1. Implemented using Next.js and React and uses server-side and client-side functionality for form handling.
1. Features modular CSS for consistent styling

# Financial Tracking: 
1. To use the financial tracking either type in the data into the data table or upload a .xlsx file.
1. You can do this by pressing the upload button and selecting a the correct file.
1. The charts are based on the first row of the sheet. If you want to have the charts represent specific info then it needs to be on the first row.
1. To be able to use the data table itself you need to install some packages:
1. npm install xlsx, npm install scheduler, react-spreadsheet, npm install chart.js, npm install react-chartjs-2
1. These packages were chosen because it allows the user to be able to interact with the website using charts. It also allows a smooth integration. 
1. If you upload a chart it will be saved in the database and will be displayed to the user automatically.
1. If you press create chart and you add a name you can create multiple different sheet tabs.
1. If you create a new tab sheet, it will be empty.
1. You can press the create column and row buttons to make the sheet bigger.

# Member Tracking: 
1. To use the financial tracking either type in the data into the data table or upload a .xlsx file.
1. You can do this by pressing the upload button and selecting a the correct file.
1. The charts are based on the first row of the sheet. If you want to have the charts represent specific info then it needs to be on the first row.
1. To be able to use the data table itself you need to install some packages:
1. npm install xlsx, npm install scheduler, react-spreadsheet, npm install chart.js, npm install react-chartjs-2
1. These packages were chosen because it allows the user to be able to interact with the website using charts. It also allows a smooth integration. 
1. If you upload a chart it will be saved in the database and will be displayed to the user automatically.
1. If you press create chart and you add a name you can create multiple different sheet tabs.
1. The search feature allows you to filter members by any field (name, phone, email, address, etc.).
1. If you create a new tab sheet, it will be empty.
1. You can press the create column and row buttons to make the sheet bigger.
1. If you click on the "contact" button, you can contact a member by email

# Calendar Tracking:
1. To use the calendar you can double click on the day that you want to add a event
1. To delete double click again and a menu will appear and give you options. Delete is one of them.
1. You can add another one by double clicking.
1. The double menu option will also give you an option to edit the event.

# Media Archive:
1. To upload a video, click the "add media" button and copy the youtube video url
1. To delete a video, click the red X in the top right corner of each video
1. Videos can be played directly in the browser by clicking the play button on the video card.


# Database Implementation
## Docker Container
* Due to future implementation concerns and team consistency, our team chose to convert our build from a Postgres-Neon database management system to a Docker container-ized database management system that runs MySQL to allow database interactions. 

# Protecting APIs and Navigable routes
* Due to our project involving a database communicating with a website, the connections and data traveling between the two need to be protected
* Our project is protected by two methods: Middleware for all of our navigable routes, and a combination of Server-Side Validation and Authorization for our API routes
* In order to validate and authorize users, our project implements a Role-Based Access Control (RBAC) System
* Because of the project's specific needs for a detailed role-based access system, we chose Auth0 as our authentication provider. 
* We used Auth0's email and password login system with username creation. We also added social connections to be able to login through Google and Github. * Auth0 has built-in account recovery and built-in login and account creation pages that we utilized in our project as well. 

## Auth0 Management API
* We are currently attempting to use Auth0's Management API to update our user's email, username, or password at their request. We are using [API Connection Docs](https://auth0.com/docs/api/management/v2/connections/post-connections) to set up a connection and [API Update Users Docs](https://auth0.com/docs/api/management/v2/users/patch-users-by-id) to update the user's information. This is still currently under development. 

## Role-Based Access Control (RBAC)
* As of 4/14/25, our project's navigable routes are guarded via RBAC
* There are 3 different roles with their own specific privileges within our application : ("BaseUser", "MinistryAdmin","SuperAdmin")
* The "Base User" role can only access the user homepage and the church creation page
* The "Ministry Admin" role can access everything the "Base User" can plus their ministry's specific routes (finances, member tracking, and calendar)
* The "Super Admin" role can access all routes currently, but in the next sprint, they will be able to access any routes associated with their church

## Next.js Middleware
* In order to guard our API routes and pages, our project uses Next.js's middleware feature to do this.
* It uses Auth0's UserID to track who is logged in, and then it gets that user's roleID to check their permissions on every navigable page