
# Setup
Start by cloning the repository: 
```console
git clone https://github.com/hayleyowen/ServeWell.git
```
Using pnpm, install dependencies: 
```console
pnpm i
```
To run server locally:
```console
pnpm run
```
To run a development server of the project:
```console
pnpm dev
```

# Database Configuration
To run the database locally, there is a .env file that holds some information regarding Docker
- DB_HOST
- DB_USER
- DB_PASSWORD
- DB_NAME
- APP_PORT

In order to run Docker, I have been using Docker Desktop on Windows. When open Docker Desktop, follow these steps:
1. Open a Terminal by clicking the button that reads "Terminal" on the bottom dock bar
2. Navigate to your local instance of the ServeWell application
3. Type ``` docker-compose up ``` to start up the Docker Container (it may take a while the first time)
4. At this point, your Docker Container should be running, and you should be able to see green dots beside your image name and container name on the Docker Desktop dashboard

In order to view your SQL tables and data,
1. Open a different terminal 
2. Type ``` docker exec -it ServeWell mysql -u root -p ``` and type in the password listed as DB_PASSWORD in the .env file
3. Once a SQL server is running, type ``` use ServeWell; ``` to enter the database.
4. From there, you can see any and all data within the database through SQL queries