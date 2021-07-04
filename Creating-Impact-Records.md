An Impact Record is a list of all of the dependencies for a part or document.  
_For example,  
Pump Assembly #1000 is dependent on motor component #1050, fan component #1060, and casing component #1070  
Pump Assembly Instructions Document #A75 is dependent on Pump Assembly #1000 and Quality Control document #C95_

The Impact Records are generated and stored in the database, and the Impact Analysis tool uses these records to determine upstream and downstream dependencies.  

The Impact Records require that the WTPart or WTDocument have an Impact Template assigned, without it, we won't be able to generate an Impact Record (see configuring WTParts and WTDocuments)  

Impact Records can be generated manually or automatically. For initial testing, the manual methods work well for verifying that everything works as expected.  For large scale usage, the automatic methods are recommended, allowing Impact Records to automatically get generated every time an applicable WTPart or WTDocument is released.  

# 1. Manual Method  
This method is good for testing  
_make sure that you have populated the Impact Template attribute on any part or document you will test, or else you will get an error message letting you that the Impact Template hasn't been assigned._  
Just replace <part number> and <part revision> with the respective number and revision
```
https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/PART/<part number>/<part revision>
https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/DOCUMENT/<document number>/<document revision>
```

# 2. Use Calculated Attribute  
This method is also good for testing, and more convenient than the Manual Method.

Set this to only be visible in the More Information layout.  

For WTParts:  
Name: Generate Impact Record  
Value:   
```
"https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/PART/"+number+"/"+revision
``` 
For WTDocuments:  
Name: Generate Impact Record  
Value:   
```
"https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/DOCUMENT/"+number+"/"+revision
``` 
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Calculated_Attribute.png)

# 3. Lifecycle Based Workflow (Recommended)
Add the following wtproprties:  
impact.release.states = comma separated list of release states ie. RELEASED,OBSOLETE  
impact.server = web address of the backend server ie. https://impact.affinityplm.com:8443  
from a windchill shell, run the following commands:  
```
xconfmanager -s impact.release.states=RELEASED,OBSOLETE -t codebase/wt.properties -p
xconfmanager -s impact.server=https://impact.affinityplm.com:8443 -t codebase/wt.properties -p
```

Import the following workflow  

Update the lifecycle template to use the new workflow whenever the state changes   
![](https://www.affinityplm.com/wp-content/uploads/2021/07/lifecycle.png)  

# 4. promotion based workflow  
(Coming Soon)  
# 5. Change Noticed based workflow  
(Coming Soon)  
# 6. listener  
(Coming Soon)  