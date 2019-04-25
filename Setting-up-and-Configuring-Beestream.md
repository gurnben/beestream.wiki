# First Time Setup and Configurations
## 1. Changing the Video Source Path, the Available Datasets, and the Database
You need to edit the `config/env/production.js` and the `config/env/development.js` files.  You need to change the MongoDB path in db, the availableDatasets list, and the videoPath.  These configure the MongoDB database to use, the analyses datasets and data channels available to view, and the path to the video source folder.  

## 2. Changing the Server Ports
If you want to run BeeStream somewhere other than localhost:3000, you're going to need to change the port!  To change the server port to run the server on, change the port value in the appropriate configuration file!

## 3. Next Steps
You should have completed all of the necessary configurations to get the site up and running.  If you're going through the setup process, you should go ahead to [Running Beestream](https://github.com/gurnben/beestream/wiki/Running-Beestream).  