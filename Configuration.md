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

