* [Create single connection](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-single-connection)
* [Create single connection with authentication enabled](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-single-connection-with-authorization-enabled)  
* [Create connection using SSH tunnel](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-using-ssh-tunnel)   
* [Create connection using SSL](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-using-ssl)   
* [Create connection to Replica Set](https://github.com/juliashibalko/robo-docs/wiki/Create-Connections#create-connection-to-replica-set)  

To create any type of connections select *File > Connect* in menu to open *MongoDB Connections* window and click *Create* link.
> Tip: use `Ctrl+N (cmd + N)` to open Connections window
   
![create-conn](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-connection-cropped.png)

## Create single connection 
To create single connection open *MongoDB Connections* window and click *Create* link. **Once you are connected, you can see all the items in your database under Collections**.   

Next fields are available for editing on the *Connection* tab:  

 Field Name | Description    
 :--- | :---    
 Type | Select type of connection: direct or replica set (sharded clusters)   
 Name | Choose any connection name that will help you to identify this connection     
 Address | Specify `host` and `port` of MongoDB server. Host can be either IPv4, IPv6, or domain name 
   
      
 
#### Example   
To connect to `mongod` running on the _local_ machine on port _27018_ :  
you would use an address contains the following:  
`127.0.0.1:27018` or `localhost:27018`   
  

To connect to a remote server running on _example.mongolab.com_ on port _27202_ hosted on [mLab](https://mlab.com/)  
use next address:  
`example.mongolab.com:27202`  

   
       
      
    
## Create single connection with authorization enabled
If `mongod` process is running with option `--auth`, authentication need to be performed. 
To create such connection, open *MongoDB Connections* window and click *Create* link. 
Specify connection name and address on *Connection* tab.   
To perform authentication switch to *Authentication* tab, check *Perform authentication* and fill in all necessary fields. **Once you are connected, you can see all the items in your database under Collections.**  
   
![auth-connection](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-auth-conn.png)

Next fields are available for editing on the *Authentication* tab:  

 Field Name | Description    
 :--- | :---    
 Database| Database in which the user is created     
 User Name | Username with which to authenticate to a MongoDB database that uses authentication. 
 Password | Password with which to authenticate to a MongoDB database that uses authentication.   
 Auth Mechanism | Authentication mechanism the `mongo` instance uses to authenticate to the `mongod` or `mongos`.
   
      
#### Authentication Mechanism
 Mechanism Name | Description | Versions supported in        
 :--- | :--- | :---    
 SCRAM-SHA-1 | Password-based challenge–response authentication mechanism |  From 3.0 and the recent.      
 MongoDB-CR | Challenge-response mechanism that authenticates users through passwords | Up to 2.6 incl. 

To learn more about Authentication mechanisms follow [mongoDB documentation](https://docs.mongodb.com/manual/core/authentication-mechanisms/).
   
   
    
## Create connection using SSH tunnel    
Robomongo supports connections that are using SSH tunneling (port forwarding via SSH). 
To set up connection via SSH create single connection, enable *SSH* tab and fill in required fields. **Once you are connected, you can see all the items in your database under Collections.** 
     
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
      
#### Example   
Need to connect to `mongod` instance running on the remote host (*examplehost.com:37017*) as user *usertest* via SSH with private key (*id_rsa*) protected by passphrase. Next settings will be applied:  
- for SSH tab:    

![ssh-tab](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-ssh-conn-sshtab.png)   

- for Connection tab:   

![connection-tab](https://github.com/juliashibalko/robo-docs/blob/master/images/final/create-ssh-conn-connectiontab.png) 
  

    

## Create connection using SSL    
A full description of SSL and certificates is beyond the scope of this article. 
If your MongoDB deployment uses SSL, to create such connection you need to fill in Connection tab with proper server address and activate *SSL* tab. **Once you are connected, you can see all the items in your database under Collections.**
Next table shows available SSL options: 

Field Name | Sub-field Name | `mongo` option | Description |    
 :--- | :--- | :--- | :---        
 Authentication Method   |  | `--ssl` | Select the way how MongoDB will authenticate user for SSL encryption mode. 
  | Self-signed certificate | `--sslAllowInvalidCertificates` | Bypasses the validation checks for server certificates and allows the use of invalid certificates.        
  | Use CA Certificate | `--sslCAFile <filename>` | Specifies the .pem file that contains the root certificate chain from the Certificate Authority. Specify the file name of the .pem file using relative or absolute paths.  
 Use PEM Cert./Key   |  |  | 
  | PEM Certificate/Key: | `--sslPEMKeyFile <filename>` | 
  | Passphrase | `--sslPEMKeyPassword <value>` |  
 CRL (Revocation List) |  | `--sslCRLFile <filename>` |    
 Invalid Hostnames  |  | `--sslAllowInvalidHostnames` |   
 
 

    
## Create connection to Replica Set   
Replication is the process of synchronizing data across multiple servers. From version 1.0.0 Robomongo supports connection to Replica Set in a single step. 
To configure the connection on *Connection* tab select *type: Replica Set or Sharded Clusters* 
**Once you are connected, you can see all the items in your database under Collections.**


Field Name | Sub-field Name | Description    
 :--- | :--- | :---       
 |  | 
  
 

