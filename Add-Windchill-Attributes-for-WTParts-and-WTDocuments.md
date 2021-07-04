The Impact Analysis tool has been per-configured with three different Impact Templates (see [Understanding Impact Templates](https://github.com/affinityplm/impact-analysis/wiki/Understanding-Impact-Templates)).  


The Engineering Design template lets the Impact Analysis tool understand that an assembly depends on the its sub-components and sub-assemblies.  
_If the sub-component changes, then the parent assembly might be impacted_  

The Assembly Procedure template lets the Impact Analysis tool understand that an assembly procedure depends on all of the assemblies and components in a part structure.  
_If the sub-component changes, then the procedure might be impacted_  

The Inspection Procedure template lets the Impact Analysis tool understand that a procedure depends on the its related documents and wtparts.  
_If the part being inspected or a reference document changes, then the inspection might be impacted_  

_By storing these dependancies, you'll be able to see all of the downstream effects of engineering changes (ie. if we change this part, we'll need to review the following assemblies, assembly documents, and inspection documents)_  

In order to use these Impact Templates, we need to add an attribute to Windchill's WTParts and WTDocuments.  

# 1. Create the enumeration:  
Create an enumeration called ImpactTemplate,  
add an entry with an Internal Value of "EngineeringDesign" and Display Value of "Engineering Design",  
add an entry with an Internal Value of "AssemblyProcedure" and Display Value of "Assembly Procedure".  
add an entry with an Internal Value of "InspectionProcedure" and Display Value of "Inspection Procedure".  

![](https://www.affinityplm.com/wp-content/uploads/2021/05/Global_Enumeration.png)  

# 2. Create the Reuseable Attributes:  
Create two reuseable string attributes called ImpactTemplate and RequiredPartBOMs.  

![](https://www.affinityplm.com/wp-content/uploads/2021/05/Reuseable_Attribute.png)

# 3. Update the WTPart and WTDocument objects:  
On each object, create a new global attribute called ImpactTemplate, use the ImpactTemplate reusable attribute, and add the ImpactTemplate enumeration.  
Add to the Create, Edit, and More Information layouts.  

On WTDocuments, create a new global attribute called RequiredPartBOMs, use the RequiredPartBOMs reuseable attribute, and unselect the Single-Value constraint.
Add to the Create, Edit, and More Information layouts.  

![](https://www.affinityplm.com/wp-content/uploads/2021/05/WTPart_Attribute.png)

![](https://www.affinityplm.com/wp-content/uploads/2021/07/RequiredPartBOMsIBA.png)

# 4. Add calculated attribute:  
_(Optional, but highly recommended)_  
Set these to only be visible in the More Information layout.  

For WTParts
Name: Impact Analysis  
Value:  
```
"http://impact.affinityplm.com/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  

For WTDocuments
Name: Impact Analysis  
Value:  
```
"http://impact.affinityplm.com/?direction=downstreamimpact&objectType=DOCUMENT&number="+number+"&revision="+revision
```  