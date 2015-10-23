Welcome to the **Add** wiki!

**Adding Version number for Meteor application**  
Include a file version.js with `version = "your version number"`   
Example : `version = "1.0.1"`  

**Creating packages in Meteor**  
Reference http://www.webtempest.com/meteor-js-packages-tutorial  
In the app root directory, create a folder named package  
`cd package `  
`meteor create --package kalathilsunil:mypackage`

**Running Meteor with external Mongodb**  
`MONGO_URL=mongodb://< mongo server >:< mongo port >/< database > meteor run -p < server >:< port >`  
`MONGO_URL=mongodb://localhost:27017/dbadd meteor run -p localhost:3000`

**Adding SMS integration**