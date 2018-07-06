## Data to be stored  
  
1. We are planning to store employee signup information  
* Username  
* Password  
* EMAIL Id  
* Contact information  
* Access level on the employee  
  
2. We are storing performer information  
* Performer name 
* Age  
* Email Id  
* Address  
* Height  
* Play Name  
* Costume  
* Character Name 
* Dominant hand 
* Estimated weight
* Corrective eyeware
* Hair color and length
* Facial hair color and length
* Piercings?
* Tattoos?
* Shoes
* Shirt
* Paint
* Medical Allergies  
  
3. Storing Performer Measurements  
* Performer name
* Chest
* Waist
* Shoes
* Inseam to Ankle
* Inseam to Floor
* Head circumference
* Neck
* Armscye
* Center Back to Waist
* Full Hip
* Half-girth
* Full Girth

4. Storing Play Details  
* Play title  
* Performer character name  
* Performer costume  
* Play date

5. Storing Designer Pull List
* Character name
* Play title
* Performer name
* Clothing item
* Color
* Notes
* Sizes
* Play date
* date to deliver the item


6. Storing Shop Pull List
* Pulled list
* Character name
* Play title
* Performer name
* Clothing item
* Color
* Notes
* Sizes

7. Rental list
* Name
* Email
* Address
* Phone Number
* Renting item
* Renting date
* Return date


## Performer Details    
![performer details](https://user-images.githubusercontent.com/31738866/42363908-f7adc278-80be-11e8-95f4-e9da3b0fc356.PNG)  
  
## Employee details
![emp details](https://user-images.githubusercontent.com/31738866/42363888-df2560c6-80be-11e8-8e66-57a619a53d68.PNG)  
  
## Mapping of functional requirements to data storage  
1. By storing the employee signup information we are going to provide the access level permissions and provide login access to the website.  
2. By storing the performer details we are going to display all the performer information in our homepage which can be accessed by everyone in the organization.  
3. We are also storing the performer's measurement information which is the key to designing a costume and it is displayed on our home page.  
4. By storing the designer pull list we can know what plays are going on and what are the items required for the play and we use this data for shop pull list and create a checklist for required items for a play.  
5. We are also storing the rental form information filled to get a clear view of what items are sent to an outsider.  
  
## ER diagram  
![blank diagram - page 1 1](https://user-images.githubusercontent.com/31742996/42232493-3154cf7e-7eb4-11e8-8d7d-cffa7938f0f0.png)

## Summary:  
The main part of this database management plan is to store the performer measurement details and to arrange them in an systematic way so that it would be easy for both the designer and the lab students to figure out what are the measurements required for designing a costume for a performer and what is the exact color and shape the costume must be made with performers comfort. For this, we are going to store all his body measurements as mentioned above and we would like to store his medical allergies list so that there would be no concern in the future with the costume designed.  
We would like to store the play details list and shop pull list so that the lab students will be well aware of the upcoming plays and make sure that all the costumes are designed and are check-listed in the list.  
  
Coming to the ER diagram the main key entities are performer and designer. we have further divided our entities for storing the values appropriately as a costume, student organizers, play, measurements and designer pull list. 

### Instructions for loading test data into the database:
We are using MongoDB to store the information that is used for our application. Following are the steps.  
**Step 1:** Open the command prompt and go to the bin location where mongo is installed and type the command mongod.exe and press enter. A server opens and waits for the connection on port 27017.  
**Commands used: mongod.exe**<br/><br/>
**Step 2:** Open another command prompt and navigate to bin location of mongo and type the command mogo.exe and press enter. The shell is connected to the port and is ready to use.  
**Commands used: mongo.exe**<br/><br/>
**Step 3:** Use command “show databases” in the shell to see the databases already in. Type “use testgdp” to use the testgdp database(if testgdp is not present, one is created for you with the name testgdp).  
**Commands used: 	show databases, use testgdp**<br/><br/>
**Step 4:** Use command “show collections” to see the collections present in testgdp database. To create a collection and insert the data, use the command “db.employeeDetails.insertMany([data])”.  
**Commands used: 	show collections, Db.employeeDetails.insertMany()**<br/><br/>
 ![image](https://user-images.githubusercontent.com/31738370/42399825-e95b8c84-8134-11e8-981f-9814d0b896f9.png)<br/><br/> 
  

**Step 5:** To view the stored data, use the command “db.employeeDetails.find()” . Use “db.employeeDetails.find().pretty()” for proper visual representation of the data.<br/><br/>

**Commands used: db.employeeDetails.find(), db.employeeDetails.find().pretty()**<br/><br/>
![image](https://user-images.githubusercontent.com/31738370/42399860-09289868-8135-11e8-8ae9-60521d45b7fe.png)<br/><br/> 
 

**Step 6:** Use steps 5 and 6 to load other data into the database  
Other data: 	Performer information  
		Performer Measurements  
		Play details  
		Designer pull list  
		Shop pull list    
			
 

