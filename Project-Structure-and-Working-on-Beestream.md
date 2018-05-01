# Project Structure
This is not a complete overview, but I'll try to offer a good summary of the file and package structure of BeeStream in the following sections.  This will be split into two sections: server and client.  The server and client are structured differently as they are as decoupled as possible.  

## Server

### Folder Structure
The The folder structure for BeeStream's server is set up to help enforce the Model-View-Controller architecture.  Code for the server is stored in the `config` and `app` folders. 

#### Config Folder
The config folder contains the following files/folders:

* **env** - This folder holds one file for each configuration.  In our case we have production.js and development.js.  These two files define the configurations when the environment variables are set to production and development.  If you want to add different configurations, add the files here.  

* **config.js** - This file simply wraps the loading of the configuration files from the env folder based on the NODE_ENV environment variable

* **express.js** - This file is **important**.  This file handles the configuration of the express server.  All middlewear, routes, socket.io configuration, etc.  **This file is called from the server.js file.**  All calls to routes go here.  

* **mongoose.js** - This file initializes the database connection using mongoose.  **This file is called from the server.js file.**  All calls to additional models go here.  

* **socketio.js** - This file creates the socket.io configuration.  **This file is called from the express.js file.**  All calls to socket.io related controllers go here.  

#### app folder
All files in this folder are named with the following convention: `<modulename>.server.<folder>.js`

The app folder has subfolders, the purpose of which will be over viewed here:

* **controllers** - this folder contains our MVC controllers.  These controllers handle the logic for the server.  This logic includes all of the logic for different CRUD modules as well as all Socket.io interactions.  

* **models** - **[not included in current build]**  This folder can be added at a later date when database models are required.  This folder should contain all mongoose models for the server.  

* **routes** - This folder contains all routing files.  The routing files should export functions that take the express app as an argument add get, post, etc. routes.  These routes should be divided up into different files that relate to the controllers.  Most non-socket.io controllers will have an associated route.  

* **views** - This folder contains all of the EJS views.  In this case, we will probably only have the index in this folder.  The index will import the rest of the web application.  This can be extended at a later time with new pages and entry points into different web applications as well.  

## Client

### Folder Structure
All of the client code is stored in the `public/app` folder.  Some additional build-related files are stored directly in the `public` folder.  We will overview build-related things in the next section.  

#### The Base Module
Every Angular app has a base module that instantiates and routes all the other modules.  In our case, this module is defined directly in the `public/app` folder.  The base module, as with every module, consists of a module, a component, and a routes file.  The base module has these 3 files:

* app.component.ts - the web application component.  This defines the actual component's template and the functionality related to the component.  This file uses the @Component decorator.  

* app.module.ts - the web application's angular module declaration.  This file uses the @NgModule decorator and lists the declarations, imports, bootstrapped components, and providers/services.  

* app.routes.ts - the web application's routes.  This defines the angular router's behavior.  For example, if you want the '/test' path to serve the component TestComponent, your routes should look like:

```
import { Routes } from '@angular/router';
import { TestComponent } from './test.component';

export const TestRoutes: Routes = [{
  path: 'archive',
  component: ArchiveComponent
}];
```

### Adding Other Modules
Other modules can be added very easily.  The procedure for adding a module is as follows:

1. Create a new folder in public/app for the module.  

2. Create a `<modulename>.component.ts`, a `<modulename>.module.ts`, a `<modulename>.routes.ts`, and a `<modulename>.template.html (for modules with an actual rendered page).  

3. Write your code!  Fill up the module, component, etc.

4. Add the <modulename>.module in the main app.module.ts file and add it to the imports list.  

## Build-related Files
Certain files have to do with building the application, here's a list:

1. **package.json** - defines the npm scripts and dependencies.  This file is used by npm for the install process and for scripts.  Edit NPM scripts here.  

2. **tsconfig.js** - the TypeScript transpiler configuration.  Change information such as the JavaScript version target here.  

3. **webpack.config.js** - the WebPack configuration file.  This one is complicated.  I recommend you do some reading [here](https://webpack.js.org/configuration/) for a nice overview.  

4. **public/bootstrap.ts** - this file bootstraps the Angular application's component.  This will be necessary for each base module we have.  This is one of our entry points for webpack and makes sure that the whole application is built.  

5. **public/polyfills.ts** - polyfills are code necessary for your application to run on certain browsers.  This file basically consists of a list of imports.  

# Working on BeeStream
If you're planning on working on BeeStream, it's recommended that you have a good grasp of the MEAN stack from top to bottom as well as some web development experience.  Some good resources are available out there, but I used a book called [MEAN Web Development - Second Edition](https://www.packtpub.com/web-development/mean-web-development-second-edition).  I don't recommend the second edition as it is already deprecated as of the time of writing the wiki, but I would suggest a similar book or a newer edition.  

## Environment/IDE's
I developed this site entirely on Ubuntu.  I recommend you develop it locally on your own computer and then migrate it to a server later.  This makes the entire process much easier, but keep in mind it may take time to get it configured on a server later.  

As for IDE's, there are JavaScript/TypeScript IDE's out there, but I simply used atom!  It's up to you!