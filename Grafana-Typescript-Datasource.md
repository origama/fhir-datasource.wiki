DISCLAIMER: All following stuff is the result about a trial and error process, reverse code engineering on already developed datasource from others repositories and from grafana source code.

@TODO: TO MOVE IN OTHER PAGE ON GRAFANA

## Understanding Grafana:
Grafana frontend is developed using React and Typescript
Grafana plugins instead can be developed using javascript and/or typescript using angular. I don't think that angular is mandatory, but a lot of datasource are developed using Angular framework.

## Grafana Datasource
Grafana Datasource is a specialized plugin, matched on Grafana Core as a Feature.
It has a main flow and main components.
It can be developed using typescript and/or javascript and it use Angular.
In this project we used typescript as language.
It can be developed using as a node project, 

### Grafana Development Prerequisite: ===
 * You can code in javascript/typescript HTML, CSS.
 * You can setup, manage a node project using npm tools
 * You can solve dependency conflict, missing library using nmp
 * You can manage package.json 
 * If you use Typescript
   * You can read/write *webpack* or similar configuration to produce an all'in-one bundle-xxx.js file ( see more following details  about building )
   * You can read/write module/namespace in typescript
 * If you use Javascript
   * You can read/write *grunt* or similar to produce an all'in-one bundle-xxx.js file ( see more following details  about building )

Grunt for javascript and Webpack for typescript, are actually the main stream tools used to develop grafana plugins/datasources.

## Grafana Typescript Datasource:

Grafana Datasource has a main flow and main components and some behaviours that must be know before you decide to  develop of a datasource.
There is currently no complete documentation. The only documentation that we can found is code.
Code, is not documented, but there are some github projects that works and grafana core code is open source, so you can understand how ti works from that.
What We have understand:

### Folder/Project Structure

Using a typescript project as skelethon folder structure is following:

```
├── package.json
├── README.md
├── tsconfig.json 
├── webpack.config.js
├── webpack.config.prod.js
├── src
│   ├── css
│   ├── datasource.ts
│   ├── img
│   ├── module.ts
│   ├── partials
│   ├── plugin.json
├── dist
```
Important things about directory and files:
 * package.json is the main file that contains all dependency needs 
 * webpack.config.js is the main file used by webpack to produce the bundle project that can be used in grafana
 * src is the directory that will contains grafana datasource code
 * dist is the target folder that could be tested in grafana ( see how to install a grafana plugin on grafana official documentation @TODO: ADD a link )

### Npm Management : Package.json
The configuration that work is following ( WARNING version are importants!!! ):
```json
{
  "name": " ... ",
  "version": " ... ",
  "description": " ... ",
  "scripts": {
    "build": "node --max-old-space-size=8192 ./node_modules/.bin/webpack-cli --config webpack.config.js",
    "dev": "webpack --mode development",
    "watch": "webpack --mode development --watch"
  },
  "author": " ... ",
  "license": " ... ",
  "dependencies": {
    "lodash": "^4.17.11",
    "moment": "2.22.2",
    "q": "1.5.0",
    "typescript": "2.8.3"
  },
  "devDependencies": {
    "@types/angular": "1.6.43",
    "@types/grafana": "git+https://git@github.com/CorpGlory/types-grafana.git",
    "@types/lodash": "4.14.110",
    "@types/moment": "2.13.0",
    "@types/q": "1.5.0",
    "babel-core": "6.26.3",
    "babel-loader": "7.1.4",
    "babel-preset-env": "1.7.0",
    "clean-webpack-plugin": "0.1.19",
    "copy-webpack-plugin": "4.5.1",
    "css-loader": "0.28.11",
    "grafana-sdk-mocks": "github:grafana/grafana-sdk-mocks",
    "ng-annotate-webpack-plugin": "0.3.0",
    "style-loader": "0.21.0",
    "ts-loader": "4.3.0",
    "webpack": "4.19.1",
    "webpack-cli": "2.1.4"
  }
}
```

### Npm Command CLI :

To execute scripts:
 * BUILD: ```bash npm run-script build```
 * DEV-MODE: ```bash npm run-script dev```
 * WATCH: ```bash npm run-script watch```

### Webpack configuration : webpack.config.json

This configuration will bundle and produce a compatible grafana plugin build.
It used on a development environment.

```javascript
const path = require('path');
const webpack = require('webpack');
const CopyWebpackPlugin = require('copy-webpack-plugin');
const CleanWebpackPlugin = require('clean-webpack-plugin');

module.exports = {
  mode:  "development",
  node: {
    fs: 'empty',
    net: 'empty',
    tls: 'empty'
  },
  context: path.join(__dirname, 'src'),
  entry: {
    'module': './module.ts'
  },
  devtool: 'source-map',
  output: {
    filename: '[name].js',
    path: path.join(__dirname, 'dist'),
    libraryTarget: 'amd'
  },
  externals: [
    'lodash', 'moment',
    function (context, request, callback) {
      var prefix = 'grafana/';
      if (request.indexOf(prefix) === 0) {
        return callback(null, request.substr(prefix.length));
      }
      callback();
    }
  ],
  plugins: [
    new CleanWebpackPlugin('dist', { allowExternal: true }),
    new webpack.optimize.OccurrenceOrderPlugin(),
    new CopyWebpackPlugin([
      { from: 'plugin.json', to: '.' },
      { from: '../README.md', to: '.' },
      { from: '../LICENSE', to: '.' },
      { from: 'partials/*', to: '.' },
      { from: 'img/*', to: '.' },
    ]),
  ],
  resolve: {
    extensions: ['.ts', '.js']
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        loaders: [
          {
            loader: 'babel-loader',
            options: { presets: ['env'] }
          },
          'ts-loader'
        ],
        exclude: /(node_modules)/,
      },
      {
        test: /\.css$/,
        use: [
          {
            loader: 'style-loader'
          },
          {
            loader: 'css-loader',
            options: {
              importLoaders: 1,
              sourceMap: true
            }
          },
        ]
      }
    ]
  }
}
```

To produce a optimized version it use the webpack.config.prod.js

```javascript
const baseWebpackConfig = require('./webpack.config');
const ngAnnotatePlugin = require('ng-annotate-webpack-plugin');
const UglifyJSPlugin = require('uglifyjs-webpack-plugin');

var conf = baseWebpackConfig;
conf.mode = 'production';

conf.plugins.push(new ngAnnotatePlugin());
conf.plugins.push(
  new UglifyJSPlugin({
  sourceMap: true,
  })
);

module.exports = conf;
```


### Grafana Datasource Source code:

It should placed inside src directory

Main files:
 * plugin.json : it describe the plugin/datasource that you are developing
 * module.ts : it exports all entry points that link Grafana datasource flow with our datasource implementations
 * datasource.ts : implementation of main module
 * partial: suggested directory that contains all html file that are used to display our metric configuration
 * css and images: directories that contains css and images



@todo : 
 * add the deferred fact: all standard method must return a defferred
 * add the grafana request template
 * add the grafana response template for each request
 * add the grafana flow : method => request => expected response
 * add the datarquest fact: backend object is developed to manage HTTP REST API


Reference used : 





