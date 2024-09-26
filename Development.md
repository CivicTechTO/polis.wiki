# Tech stack
Backend:
* Typescript
* Express.js
* PostgreSQL
* Clojure (Math)

Frontend:
* ReactJS

Deployment:
* Docker
* Docker compose
* Docker swarm (we are testing)
* Kubernetes (we plan to test)

# Develop with Docker Compose
Run the services with Docker Compose locally
1. If it is your first time setup on the machine
```bash
# Get all code and configuration files
git clone https://github.com/compdemocracy/polis.git
# Enter the correct directory as working directory
cd polis
# Build all docker image and configurate environment for multiple docker instances using `docker compose`
docker compose --env-file example.env up --build 
```
> ⚠️ Usually it end up running into error in connection with database. Press and hold `Ctrl` and the press `C` until it stops. Then follow step 2 to restart the server.

2. Start the server
```bash
docker compose --env-file example.env up
```

3. Check the UI and behavior in browser

4. Edit the code

5. Restart the server
```bash
# Press and hold `Ctrl` and the press `C` now docker compose is stopping
#^C

# Start the server
docker compose --env-file example.env up
```

# Develop UI with storybook
The repository is [https://github.com/CivicTechTO/polis-storybook](https://github.com/CivicTechTO/polis-storybook)
## Requirements
* NodeJS v18
* Git
## How to setup and run story book
1. If you have not installed Node.js, install it
```bash
# Installing Node Version Manager
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
# Use Node Version Manager to install version 18 of Node
nvm install 18
# Start using version 18 of Node
nvm use 18
```
2. Clone the polis-storybook directory and enter the directory, pull all submodules from GitHub
```bash
git checkout https://github.com/CivicTechTO/polis-storybook
cd polis-storybook

git submodule update --init
```
3. use `npm` command to run the UI
```bash
npm install
```
4. use `npm` command to run the UI
```bash
npm run storybook
```