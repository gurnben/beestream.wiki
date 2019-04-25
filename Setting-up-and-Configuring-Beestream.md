# First Time Setup and Configurations
## 1. Changing the Video Source Path, the Available Datasets, and the Database
You need to edit the `config/env/production.js` and the `config/env/development.js` files.  You need to change the MongoDB path in db, the availableDatasets list, and the videoPath.  These configure the MongoDB database to use, the analyses datasets and data channels available to view, and the path to the video source folder.  

## 2. Enabling Production Mode
If you want to run the site in production mode, you need to uncomment line 11 in `beestream/public/bootstrap.ts`:
```
//enableProdMode(); //TODO: Uncomment to enable production mode.
```

## 3. Changing the Server Ports
If you want to run BeeStream somewhere other than localhost:3000, you're going to need to change the port!  To change the server port to run Express on, change the following line in `server.js`
```
app.listen(<PORT>);
```
and change the port value to the desired port.  Keep in mind, the code may have 3000 in by default.  Just change it to the port you want and you should be good to go!

## 4. Next Steps
You should have completed all of the necessary configurations to get the site up and running.  If you're going through the setup process, you should go ahead to [Running Beestream](https://github.com/gurnben/beestream/wiki/Running-Beestream).  