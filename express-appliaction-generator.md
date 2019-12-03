### The app.js file is the entry-point of your application.
### The package.json file contains all of your dependencies and various details regarding your project.
### The bin folder should contain the various configuration startup scripts for your application.
_**For example,**_ instead of applying all the Express middleware in the app.js file, you module.exports = {} them from their own configuration file and require them in app.js. [additional info LINK]
### The views folder contains all of your server-side views.

### The public folder contains all of your front-end code.

### The routes folder contains all the routes that you have created for your application.

As stated in the official documentation, be aware that this is just one way to organize your code.
You should test it out and see if it fits your project.

_This thread_ gives a deeper answer about the www file specifically: [ What does "./bin/www" do in Express 4.x?  ](https://stackoverflow.com/questions/23169941/what-does-bin-www-do-in-express-4-x)
Basically, running your app from the _www file (which calls app.js)_ allows you to _start your app with different configurations._ You might have a "www" file representing the way the app should be run when on the web, a "dev" file that you, as the developer, would run, a "test" file you would run when running tests, etc. Read the thread linked above for more deta