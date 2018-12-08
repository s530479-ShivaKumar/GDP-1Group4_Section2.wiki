### What are the requirements for deploying your code?  
1. A working application.
2. Need to have an account in any one of the deployment tools.
3. Need to have git repository link of the project deploying.

* Add Procfile which contains commmand to run the app (web: node main.js).
* Add required scripts in package.json (start : node main.js).
* Add node engines (engines : {node : 10.x }).

### What steps must a developer take to deploy your code to production?
 1. Download and install heroku CLI in  your local system.
1. Then use the command  **$ heroku Login** to login into your heroku account and then follow the prompts to create an SSH public key.
1. Use the command **$ heroku create** , which will create an empty repository in heroku with associated git repository.
1.** $ git add .** - Add file to repository
1. **$ git commit -am "Deploy app"** - Commit the files to the repository.
1. **$ git push heroku master** this command is used to push our local repository code to the heroku remote.
1.  Deployment of the application into the heroku is done after this use **$ heroku open** to open the application in heroku server.

## **Heroku deployment**

* We tried to deploy our application on heroku platform but we are facing issues on internal server and also it says we need to download the external font required for website.
* So deploying in the heroku platform is not possible for our web application.

![error page](https://user-images.githubusercontent.com/31738370/49681663-6a7fb880-fa6b-11e8-8380-cec3018235d2.jpeg)
![screenshot 193](https://user-images.githubusercontent.com/31713727/49679983-22ee3200-fa55-11e8-93c4-5ebadbef8d11.png).
