# First Time Setup and Configurations
## 1. Changing the Webpack Build Path
Before running Beestream for the first time you need to edit the `webpack.config.js` file found in the `beestream` directory.  You need to find the line marked below:
```
	output: {
		path: '/home/gurnben/Projects/beestream/beestream/public/build', << This line needs to be changed
		filename: '[name].js',
	},
```
and replace the string entry after `path: ` with the absolute path to the `public/build` directory.  This means you need to replace it with `<path to beestream folder>/beestream/public/build`.  

## 2. Changing the Video Source Path
You need to edit the `config/env/production.js` and the `config/env/development.js` files.  You need to change the MongoDB path in db, the avaliableHives list, and the videoPath.  These configure the MongoDB database to use, the hives/folders available to view, and the path to the video source folder.  