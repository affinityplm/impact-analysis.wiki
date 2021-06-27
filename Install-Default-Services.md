# 0. Supported Operating Systems:  
the impact-analysis tool can be installed on any operating system that supports docker swarm.  
Tested OS: Ubuntu and Windows 10  
  
# 1. Get a server  
it could be a physical machine, or a virtual machine.  
_The commands in this guide are written for an AWS EC2 Ubuntu Server_

## 1a. configure the hostname of the server:  
(for the rest of the guide, I'll be using impact.affinityplm.com)  
```
sudo hostnamectl set-hostname impact.affinityplm.com
```
_If needed, configure your network's DNS to allow other computers on your network to reach this computer by the hostname_  

# 2. Download installation and configuration files:  
```
git clone https://github.com/affinityplm/impact-analysis.git
```

# 3. Allow the script to execute  
```
cd impact-analysis
chmod +x install.sh
```

# 4. Update Database and Windchill credentials  
## Database:  
update the **database-credentials.txt** file with username and password you want to use with your MongoDatabase  
_once the installation is done you can delete the database-credentials.txt file_  
the format will be the following:  
```
username=MongoUsername  
password=MongoPassword  
```

## Windchill:  
update the **windchill-credentials.txt** file with the username and password of the account you want to use to connect to the Windchill Application.  
_once the installation is done you can delete the windchill-credentials.txt file_  
the format will be the following:  
```
username=WindchillUsername  
password=WindchillPassword  
```

update **configurations/systemConfig.json**  
In this file, you'll need to update the Windchill serverAddress, replace the existing URL with the URL for your server.  
Second, you'll need to provide the default View for your wtparts, for a fresh Windchill Installation, it is 'Design' but you might have changed it.  
for example:  
```
"windchill":{  
        "serverAddress":"http://plm.mycompany.com/Windchill",
        "PartView":"Engineering"
    }
```  
# 5. Run the installer  
```
./install.sh
```

# 6. After a few minutes test if the installation was successful, go to:  
_Replace impact.affinityplm.com with the hostname you used in step 1a_  
frontend service: https://impact.affinityplm.com  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/impactFrontEnd.png)  
backend service: https://impact.affinityplm.com:8443  
![](https://www.affinityplm.com/wp-content/uploads/2021/05/impactBackend.png)  