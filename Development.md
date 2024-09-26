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