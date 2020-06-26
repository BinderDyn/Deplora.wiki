Handles access to the different configuration and persists them in a human readable format

***

## API

### **GetConfigurationByID**
_Gets the corresponding deploy configuration by GUID_
* **Guid** configurationId - the id to search for in all configurations
* **string** configFilePath (optional) - the path to look for the configuration if differs from default
_Note: Normally you don't need to load a single configuration but would load the whole application configuration to update it as a whole_

### **GetApplicationConfiguration**
_Returns the applications configuration deserialized into an object from XML_
* **string** configFilePath - the path to look for the configuration if differs from default

### **SaveApplicationConfigurationToFile**
_Saves or creates a new Configuration for the app_
* **ApplicationConfiguration** applicationConfigurationState - the state of the configuration to save back to the file
* **string** configFilePath - the path of the configuration to save the file to