Handles starting/stopping IIS websites and application pools. Initialized with application pool name, iisPath of the system and the name of the website

***

## **API**

### **ExecuteCommand**
_Executes the commands given and terminates_
* **string** command - the command to be executed (do not use /C, it's already included)

### **StartWebsite**
_Starts the website in IIS by its name_

### **StopWebsite**
_Stops the website in IIS by its name_

### **StartAppPool**
_Starts the application pool in IIS by its name_

### **StopAppPool**
_Stops the application pool in IIS by its name_

