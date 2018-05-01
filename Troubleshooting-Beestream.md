# Introduction
The troubleshooting page is far from comprehensive, but I'll try to include some of the common errors below, as well as some notes about issues I encountered while developing BeeStream.  

## Mongoose Schema Not Found
If you get an error that the schema was not found, check `mongoose.js` and make sure that you import models there.  Also check that you imported and ran `mongoose.js` in `server.js`.  I ran into this error and I hadn't imported my models in `mongoose.js` and I hadn't correctly ordered imports in server.js.  Namely, you need to require the `mongoose.js` file in your `server.js` file before you require `express.js`.  Your `mongoose.js` require statement should look like this:

```
require('config/mongoose.js')();
```

## More Sections Coming