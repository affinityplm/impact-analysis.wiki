In order for the Impact Analysis tool to be able to read links between windchill objects, we need to add a xml file to your Windchill system.  

Take the following file and add it to the %Windchill Home%/tasks/com/affinityplm folder (you'll probably need to create the affinityplm folder if it doesn't exist)  
[queryLink.xml](https://github.com/affinityplm/impact-analysis/blob/8f540484971493b078df44a62e7e7d6bdde43e8b/queryLink.xml)



When done, it should look similar to this:   
![](https://www.affinityplm.com/wp-content/uploads/2021/07/querylinkIETask.png)  

All done, no need to restart InfoEngine Tasks are immediately usable.  