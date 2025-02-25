
# Setup
Start by cloning the repository: 
```console
git clone https://github.com/seanb0/ServeWell.git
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
3. Type ```console docker-compose up ``` to start up the Docker Container (it may take a while the first time)