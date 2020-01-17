# Welcome to the Curricula UI wiki!

## How to Work and Develop on Curricula

To work on the code of Curricula, you'll need
recent versions of the following software installed on your local machine.

| Library                                                              | Version         | Purpose                                                            |  
| -------------                                                        | -------------   | -------------                                                      |  
| [Typescript](https://www.typescriptlang.org/)                        | 3.74            | Used to install [typescript](https://www.typescriptlang.org/) and its dependencies |  
| [Node.js](https://nodejs.org/en/)                                    | >12.0           | Open-source, cross platform, Javascript runtime environment
| [NPM](https://www.npmjs.com/) + npm-based packages                   | >6.0            | Package manager for Javascript programming language                                       |  

### Check System Requirements

Open a terminal on your local machine, paste the following, and run: :runner:

```bash
check(){
    nodeversion=$(node --version)
    npmversion=$(npm --version)

echo "Node: $nodeversion  NPM: $npmversion"
} 
check
```
If, you see output on your terminal for NODE and NPM.. Great! Let's continue.

Else, check out [this](https://www.npmjs.com/get-npm) source for troubleshooting.

### Install Dependencies

The User Interface is built on top of `create-react-app`. Additional documentation available [here](https://create-react-app.dev/docs/getting-started).

We assume you have node 12.0 or later installed. If not, please download from [NodeJS](https://nodejs.org/en/download/).

---

1. Navigate to a new directory on your local machine. Clone the repo. Then, install dependencies. 

```bash
mkdir Curricula && cd Curricula
git clone https://github.com/revaturelabs/Curricula-UI.git
npm install
```

2. After installation is finished, you can test the application locally. 

```bash
npm start
```

Happy Curricula-ing! :bookmark_tabs: :open_file_folder: :ledger:

---

## API Documentation

Checkout the [API Documentation](https://github.com/revaturelabs/Curricula-UI/wiki/Styleguide:-API-Documentation)
