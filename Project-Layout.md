## divided by client/server code
```
.
├── client #client code
├── server #server code
├── .gitignore #list of files to ignore in index
├── bower.json #front end components (bootstrap,angular,font-awesome,etc.), download with `bower install`
├── .travis.yml #travis-ci config for builds
├── .bowerrc #configuration for bower, output directory
├── gulpfile.js #task manager, dev only
├── package.json #backend components, download with `npm install`
├── procfile #heroku app type identifier
├── readme.md #readme
└── server.js #node server
```


```
.
└── client
    ├── src #source code
    │   └── js,css,views
    ├── lib #3rd party vendor libaries
    │   └── libaries
    └── test #all test sources
        └── unit tests
.
└── server
    ├── apis #api routes
    │   └── express api routes
    ├── models #domain objects
    │   └── mongoose models
    ├── config.json #server configs
    └── server.js #node server
