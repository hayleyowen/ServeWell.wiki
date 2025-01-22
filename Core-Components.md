# Church Creation: 
The process of registering a church. It features a multi-step form divided into three key sections: Church details, Contact information, and Account settings
# Financial Tracking: 
To use the financial tracking either type in the data into the data table or upload a .xlsx file.
You can do this by pressing the upload button and selecting a the correct file.

# Member Tracking: 


# Database Implementation

## Postgres
1. Because this project is being deployed using Vercel, the Postgres database was chosen.
1. Vercel has integrations for a Postgres database through Neon Console.
1. By adding needing environment variables to the .env file, the database will connect to the project easily

## Neon
1. Neon's integration with Vercel made it the clear choice for managing the database
1. Added to that, Neon offers a serverless database, meaning more easily altered by our team as a whole throughout the development process