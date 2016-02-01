##Settings (MVC::Domain::Settings)    
    
Set or gets configurations from a json file. E.g:   
    
    var s = new Settings();    
    //sets municipality   
    s.Municipality = "Växjö";   
    //Gets municipality   
    var vaxjo = s.Municipality;


    
The class has 2 private methods that reads or writes to an json file.    
####LoadSettings()   
Will load all settings from a json file to a instance variable    
    
   
####SaveSettings(string pathInJson, string key, string value)   
Saves settings to json file    