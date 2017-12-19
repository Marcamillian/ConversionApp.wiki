Status : Planning

Utilising build scripts could help me make the site compatible with browsers that haven't fully implemented ES6 (babel) and allow me to import modules in client code (browserify) for easier unit testing of my code.

Currently I am looking at other elements of the app and will return to these notes at a later point. 


# Browserify

In previous projects I have used [browserify](https://www.npmjs.com/package/browserify)to use modules on node when building projects. This helped me to
- Manage code in separate files
- Easily test code using [tap](https://www.npmjs.com/package/tape) for test driven design

# Babel

 Since picking up some nice new ES6 features from the Google Developer Challenge Scholarship I want to be able to use them in my code - using babel to make them safe in older browsers.

# Current Plan

At the moment I am thinking of using an npm build script to transpile and copy my code into a separate distribution folder

* src
    * client
    * server
* dist
    * server
    * public