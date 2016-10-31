* [Create single connection](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-single-connection)
* [Create single connection with authentication enabled](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-single-connection-with-authorization-enabled)  
* [Create connection using SSH tunnel](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-using-ssh-tunnel)   
* [Create connection using SSL](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-using-ssl)   
* [Create connection to Replica Set](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-to-replica-set)  


## Create single connection 
To create single connection to the server click *File > Connect* to open *MongoDB Connections* window and click *Create* link.   

![create-connection](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-connection-cropped.png)

> Tips: use `Ctrl+N (cmd + N)` to open Connections window

Next fields are available for editing on the *Connection* tab:  

 Field Name | Description    
 :--- | :---    
 Name | Choose any connection name that will help you to identify this connection     
 Address | Specify `host` and `port` of MongoDB server. Host can be either IPv4, IPv6, or domain name 
   
      
 
####Example   
To connect to `mongod` running on the _local_ machine on port _27018_ :  
you would use an address contains the following:  
`127.0.0.1:27018` or `localhost:27018`   
  

To connect to a remote server running on _example.mongolab.com_ on port _27202_ hosted on [mLab](https://mlab.com/)  
use next address:  
`example.mongolab.com:27202`  

:exclamation: **Note:** for now we have disabled feature that allows user to connect from URI ([proper ticket on gitHub](https://github.com/paralect/robomongo/issues/600)). Please refer to [MongoDB documentation](https://docs.mongodb.com/manual/reference/connection-string/) to see more information.
    
       
      
    
## Create single connection with authorization enabled
If `mongod` process is running with option `--auth`, authentication need to be performed. 
To create such connection, open *MongoDB Connections* window and click *Create* link. 
Specify connection name and address on *Connection* tab.   
To perform authentication switch to *Authentication* tab, check *Perform authentication* and fill in all necessary fields.   
   
![auth-connection](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-auth-conn.png)

Next fields are available for editing on the *Authentication* tab:  

 Field Name | Description    
 :--- | :---    
 Database| Database in which the user is created     
 User Name | Username with which to authenticate to a MongoDB database that uses authentication. 
 Password | Password with which to authenticate to a MongoDB database that uses authentication.   
 Auth Mechanism | Authentication mechanism the `mongo` instance uses to authenticate to the `mongod` or `mongos`.
   
      
####Authentication Mechanism
 Mechanism Name | Description | Versions supported in        
 :--- | :--- | :---    
 SCRAM-SHA-1 | Password-based challenge–response authentication mechanism |  From 3.0 and the recent.      
 MongoDB-CR | Challenge-response mechanism that authenticates users through passwords | Up to 2.6 incl. 

To learn more about Authentication mechanisms follow [mongoDB documentation](https://docs.mongodb.com/manual/core/authentication-mechanisms/).
   
   
    
## Create connection using SSH tunnel    
Robomongo supports connections that are using SSH tunneling (port forwarding via SSH). 
To set up connection via SSH create single connection, enable *SSH* tab and fill in required fields. 
     
Fields described below are available for editing on the *SSH* tab:  

 Field Name | Sub-field Name | Description    
 :--- | :--- | :---       
 SSH Address     |  | 
  | SSH Host | Host of remote MongoDB server. Host can be either IPv4, IPv6, or domain name     
  | SSH Port | Port used by SSH protocol. Default value is `22` and usually it stays the same for all connections.  
 SSH User Name   |   | Username with which to authenticate to a MongoDB database that uses authentication. 
 SSH Auth Method |   |    
  | Private Key | Authentication mechanism   
  | Passphrase | Authentication mechanism     
  | Password | Password with which to authenticate to a MongoDB database that uses authentication.    
 
Ask for passphrase/password each time
      
####Example   
Need to connect to `mongod` instance running on the remote host (*examplehost.com:37017*) as user *usertest* via SSH with private key authentication (*id_rsa*) protected by passphrase.  use next settings:  
For SSH tab:    

![ssh-tab](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-ssh-conn-sshtab.png)   

For Connection tab:   

![connection-tab](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-ssh-conn-connectiontab.png) 
  

    

## Create connection using SSL    
If you need to create connection with SSL encryption enabled, need to activate *SSL* tab.


Field Name | Sub-field Name | Description    
 :--- | :--- | :---       
 Authentication Method   |  | 
  | Self-signed certificate |        
  | Use CA Certificate |  
 Use PEM Cert./Key   |   | 
  | PEM Certificate/Key: |
  | Passphrase |
 CRL (Revocation List) |  |    
 Invalid Hostnames  |  |   
 
 

    
## Create connection to Replica Set   
Replication is the process of synchronizing data across multiple servers. From version 1.0.0 Robomongo supports connection to Replica Set in a single step.


Field Name | Sub-field Name | Description    
 :--- | :--- | :---       
 |  | 
  
 

