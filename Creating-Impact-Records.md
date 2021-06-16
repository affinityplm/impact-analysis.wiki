# 1. manual method  
```
https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/PART/<part number>/<part revision>
```

# 2. calculated attribute  
Set this to only be visible in the More Information layout.  
Name: Generate Impact Record  
Value:   
```
"https://impact.affinityplm.com:8443/Windchill/extractImpactInfo/PART/"+number+"/"+revision
``` 
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Calculated_Attribute.png)

# 3. lifecycle based workflow 
Add the following wtproprties:  
impact.release.states = comma separated list of release states ie. RELEASED,OBSOLETE  
impact.server = web address of the backend server ie. http://192.168.1.14:8000  
from a windchill shell, run the following commands:  
```
xconfmanager -s impact.release.states=RELEASED,OBSOLETE -t codebase/wt.properties -p
xconfmanager -s impact.server=https://192.168.1.14:8443 -t codebase/wt.properties -p
```

Import the following workflow  

Update the lifecycle template to use the new workflow whenever the state changes   

# 4. promotion based workflow  

# 5. Change Noticed based workflow  

# 6. listener