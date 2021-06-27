The Impact Analysis tool has been per-configured with an Impact Template for engineering designs (see understanding Impact Templates) 
The Engineering Design template lets the Impact Analysis tool understand that an assembly depends on the its sub-components and sub-assemblies  
_If the sub-component changes, then the parent assembly might be impacted_  

In order to use the Engineering Designs Impact Template, we need to add an attribute to Windchill's wtparts.  

# 1. Create the enumeration:  
Create an enumeration called ImpactTemplate, add an entry with an Internal Value of "EngineeringDesign" and Display Value of "Engineering Design".  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Global_Enumeration.png)  

# 2. Create the Reuseable Attribute:  
Create a reuseable string attribute called ImpactTemplate.  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Reuseable_Attribute.png)

# 3. Update the WTPart object:  
On WTParts, create a new global attribute called ImpactTemplate, use the ImpactTemplate reusable attribute, and add the ImpactTemplate enumeration.  
Add to the Create, Edit, and More Information layouts.    
![](https://www.affinityplm.com/wp-content/uploads/2021/05/WTPart_Attribute.png)

# 4. Add calculated attribute:  
_(Optional, but highly recommended)_  
Set these to only be visible in the More Information layout.  
Name: Impact Analysis URL  
Value:  
```
"http://impact.affinityplm.com/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  







``` 