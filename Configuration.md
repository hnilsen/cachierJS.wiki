# Configuration parameters

```javascript
   var config = {
        prefix: "__ls__",
        debug: false,
        hashLength: 32,
        hashCheck: /^[0-9a-f]{32}$/i, // 32 character hex (lower case)
        outputToConsole: console.log.bind(console),
        outputError: console.error.bind(console),
        cachebustFileTypes: undefined, // these files should be cache-busted, undefined means all, can be specified with an array [".js",".css"]
        tamperCheckFileTypes: undefined, // undefined means all, can be specified with an array [".js",".css"]
        progressStates: loadStates.ADD + loadStates.NOUPDATE + loadStates.REPLACE + loadStates.REMOVE + loadStates.TAMPEREDREMOVE,
        doTamperCheckOnLoad: false, // perform tamper checking on dynamic script/css/page load
        doTamperCheckOnInit: true, // perform tamper checking when preloader is initialized
        tamperChecker: function (file) { // included YaMD5 hasher can be overwritten by a different hasher
            return window.YaMD5.hashStr(file);
        },
        resourceTimeout: 30000
    };
```

## prefix

String, i.e. `__prefix__`. Preferred prefix for your resources. This will be prefixed to all files that are stored in LocalStorage, and separate your files into your own namespace.

## debug

Boolean. Will output debug information to console when `true`, and nothing when `false`.

## hashLength

Integer. hashLength is the length of the hash you're supplying. A hash function can be swapped out, and the corresponding hashes can change with it. MD5 provides a 32 character hash, which is the default.

## hashCheck

RegExp. A function to validate a hash, usually by length and contents `[a-z][0-9]`.

## outputToConsole

Function bind. If you'd like to get the output called to a different function, you can change the bind to something more to your liking. 

## outputError

Function bind. Same as above, but for errors.

## cachebustFileTypes

Array. File types that should be cache busted. In face you want only cache busting for specific files, you can  set up an array of the file types that will trigger a cache bust, i.e. `[".js",".css"]`. `undefined` equals busting of all files.

## tamperCheckFileTypes

Array. Same as above, but for tamper checking. In case tamper checking only certain files is important, you can supply an array with different file types, i.e. `[".js",".css"]`. `undefined` equals tamperchecking of all files.

## progressStates

There are five progress states.

-1. ADD
 - files added will have this state

-2. NOUPDATE
 - files with no change will have this state

-4. REPLACE
 - files that exist, but with a different hash will have this state

-8. REMOVE
 - files that no longer exist in the manifest will have this state

-16. TAMPER
 - files that are tampered will have this state

Recommended progress state is ADD and REPLACE, 1 + 4.

## doTamperCheckOnLoad

## doTamperCheckOnInit

## tamperChecker

## resourceTimeout