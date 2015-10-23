Welcome to the **Add** wiki!

**Adding Version number for Meteor application**  
Include a file version.js with `version = "your version number"`   
Example : `version = "1.0.1"`  

**Creating packages in Meteor**  
Reference http://www.webtempest.com/meteor-js-packages-tutorial  
In the app root directory, create a folder named package  
`cd package `  
`meteor create --package kalathilsunil:my package`

`Package.describe({`  
  `name: 'sks:devicerotation',`  
  `version: '0.0.1',`  
  `// Brief, one-line summary of the package.`  
  `summary: '',`  
  `// URL to the Git repository containing the source code for this package.`  
  `git: '',`  
  `// By default, Meteor will default to using README.md for documentation.`  
  `// To avoid submitting documentation, set this field to null.`  
  `documentation: 'README.md'`  
`});`

`Package.onUse(function(api) {`  
  `api.versionsFrom('1.1.0.2');`  
  `//api.use('deps');`  
  `//api.use('underscore');`  
  `api.addFiles('devicerotation.js','client');`  
  
`});`

`Package.onTest(function(api) {`  
  `api.use('tinytest');`  
  `api.use('sks:devicerotation');`  
  `api.addFiles('devicerotation-tests.js');`  
`});`  


**Running Meteor with external Mongodb**  
`MONGO_URL=mongodb://< mongo server >:< mongo port >/< database > meteor run -p < server >:< port >`  
`MONGO_URL=mongodb://localhost:27017/dbadd meteor run -p localhost:3000`

**Adding SMS integration**