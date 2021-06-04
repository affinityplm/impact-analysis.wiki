The next steps walk through the changes you can to make to Windchill's wtparts to help users find the related impact analysis.  

1. Create the enumeration:  
Create an enumeration called ImpactTemplate, add an entry with an Internal Value of "EngineeringDesign" and Display Value of "Engineering Design".  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Global_Enumeration.png)  

2. Create the Reuseable Attribute:  
Create a reuseable string attribute called ImpactTemplate.  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Reuseable_Attribute.png)

3. Update the WTPart object:  
On WTParts, create a new global attribute called ImpactTemplate, use the ImpactTemplate reusable attribute, and add the ImpactTemplate enumeration.  
Add to the Create, Edit, and More Information layouts.    
![](https://www.affinityplm.com/wp-content/uploads/2021/05/WTPart_Attribute.png)

4. Add calculated attributes:  
Set these to only be visible in the More Information layout.  
Name: Impact Analysis URL  
Value:  
```
"http://impact.affinityplm.com:3000/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  
Name: Generate Impact Record  
Value:   
```
"http://impact.affinityplm.com:8000/Windchill/extractImpactInfo/PART/"+number+"/"+revision
``` 
![](https://www.affinityplm.com/wp-content/uploads/2021/05/Calculated_Attribute.png)







``` 