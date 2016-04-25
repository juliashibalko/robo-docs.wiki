# Welcome to Robomongo 

[Robomongo](https://robomongo.org/) - is a shell-centric cross-platform MongoDB management tool. Unlike most other MongoDB admin UI tools, Robomongo embeds the actual `mongo` shell in a tabbed interface with access to a shell command line as well as GUI interaction.

Table of Contents:
* Get started
* Modules
 * Create connection

### 1. Create single connection
To create single connection to your remote server with running `mongod` instance, you need to open 'MongoDB Connections' window and click 'Create' link:  
> Tips: use `Ctrl+N` to open Connections window

Next fields are available for editing on the 'Connection Settings' window:  
- **Name**  
Choose any connection name that will help you to identify this connection.  

- **Address**  
Specify `host` and `port` of MongoDB server. Host can be either IPv4, IPv6 or domain name.

  
  
>#####Example  
>To connect to `mongod` running on the **local** machine on port **27018** :  
>you would use an address contains the following:  
>`127.0.0.1:27018`  
  

>To connect to a remote server hosted on [mLab (ex-MongoLab)](https://mlab.com/)  
>use next address:  
>`testdomain.mongolab.com:27202`  


Note: for now we have disabled feature that allows user to connect from URL stringmongodb://db.examplename.net:27017/?authSource=admin