Getting started with Typescript 

**Step 1:**
Download the project/clone the project by following command:

->git clone https://github.com/dmsbilas/js_typescript_webpack_starter.git

**Step 2:**
After download the project open the command prompt and go to the project directory. Write following command:
->npm install

This command will install all necessary node modules. See package.json file for node module list. I have given following node modules:
"dependencies": {
  "http-server": "^0.9.0",
  "path": "^0.12.7",
  "ts-loader": "^0.8.2",
  "typescript": "^1.8.10",
  "webpack": "^1.13.2"
}

Here, "http-server" will work as a server. "path" will work for accessing file through path. "typescript" module will work for javascript 
super set known as typescript."webpack" is a powerful tool for typescript to javascript compilation. Compiling typescript to javascript is  known as transpiling. "ts-loader" is used by webpack.

Description of necessary files:
webpack.config.js file is used for webpack configuration. See this file
**Step 3:**
After installing all node modules , starter package is ready for go. 
Run the server by following command:
**npm start**

This command will start the server at designated port written into package.json file.

**Step 4:**
Writing following command will compile and deploy the project to run:
**npm run webpack**

For default package.json file, go to http://localhost:9000 and see the starter project running. Now you are ready to go for further development.

