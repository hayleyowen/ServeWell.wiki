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

# Member Tracking: 
1. To use the financial tracking either type in the data into the data table or upload a .xlsx file.
1. You can do this by pressing the upload button and selecting a the correct file.
1. The charts are based on the first row of the sheet. If you want to have the charts represent specific info then it needs to be on the first row.
1. To be able to use the data table itself you need to install some packages:
1. npm install xlsx, npm install scheduler, react-spreadsheet, npm install chart.js, npm install react-chartjs-2
1. These packages were chosen because it allows the user to be able to interact with the website using charts. It also allows a smooth integration. 
1. If you upload a chart it will be saved in the database and will be displayed to the user automatically.

# Database Implementation
## Postgres
1. Because this project is being deployed using Vercel, the Postgres database was chosen.
1. Vercel has integrations for a Postgres database through Neon Console.
1. By adding needing environment variables to the .env file, the database will connect to the project easily

## Neon
1. Neon's integration with Vercel made it the clear choice for managing the database
1. Added to that, Neon offers a serverless database, meaning more easily altered by our team as a whole throughout the development process

# Authentication
* Because of the project's specific needs for a detailed role-based access system, we chose Auth0 as our authentication provider. 
* We used Auth0's email and password login system with username creation. We also added social connections to be able to login through Google and Github. Auth0 has built-in account recovery and built-in login and account creation pages that we utilized in our project as well. 