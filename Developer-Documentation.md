## Tools/services used to run the application:  

The following are the tools/services used to run the costume designing application:

* Node.js platform
* Express web framework   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - express-handlebars  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - express-validator  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - express-session
* MVC design pattern
* Mongoose  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - MongoDB  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - MongoDB Atlas    
* Nodemailer
* Passport
* BootStrap framework for responsive design
* Randomstring
* Crypto
* Flash
* EJS templating engine  


## Directions to set up a development environment:  

### Prerequisites

The first step is to set up a development environment is to download and install the following:

* Node.js 
* Git version control system

### Get started

Next step is to clone this repository to your local machine in windows os:

* You need to right click on the folder and click git clone => Enter the url: https://github.com/s530479-ShivaKumar/GDP-1Group4_Section2.git
* Click OK and then the entire source code will be downloaded to your local machine. 

### Live updates

* Install nodemon globally to enable updates.

To automatically restart the application whenever the changes are detected in the file directory we use the tool nodemon. Right-click on the folder => Click "Open Command Window Here as Administrator" => Enter the following commands

```
> npm install -g nodemon
```

* Install the dependencies in the local node_modules folder.

Run npm install before you run the application to install all the dependencies in the package.json file.

```
> npm install
```
## Directions to run the code for testing:

### To run the application

We use nodemon main to start the application server.

* Right-click on the folder => Click "Open Command Window Here as Administrator" => Enter the following command: 
```
> nodemon main.js
```
You will be stated that server started on port 8089

* Open your browser and enter [http://localhost:8089/](http://localhost:8089/)

* Press CTRL+C to stop the web application in command window.

### Building and editing the code

* Install Visual Studio Code.

* Right-click on your project folder and select "Open with Code".

* To type commands from within VS Code, from the VS Code menu, select View / Integrated Terminal.

RECOMMENDED: 

- Under VS Code menu "File" option, check "Autosave"

## Application structure

* Controller/- logic for handling client requests
* Images- It holds all the images in the application
* models/- schema descriptions for custom data types
* routes/- route definitions for the API
* Assets/- It has Javascript and css used to style the webpage
* seeder/-  seed data loaded each time the application starts
* test/- It contains files to test the application
* Views/- embedded JavaScript and HTML used to create dynamic pages
* main.js -  Starting point for the application. Defines the express server, requires routes and models. Loads everything and begins listening for events.
* package.json - It consists of all the dependencies






