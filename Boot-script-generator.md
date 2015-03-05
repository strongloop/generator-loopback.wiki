#What
The generator creates an asynchronous or synchronous boot script skeleton file in `/server/boot`.

#Why
To prevent users from having to write boilerplate code each time they want to use a boot script.

#How

```
slc loopback:boot-script [your-script-name]
```

If you do not provide a script name, you will be prompted to provide one. Next, you will be prompted to choose `async` or `sync` for the type of boot script to generate.

##Async boot script

Runs asynchronously, file contents look like:

```
module.exports = function(app, cb) {
  
  cb();
};

```

>Notice the callback (ie. `cb`);

##Sync boot script

Runs synchronously, file contents look like:

```
module.exports = function(app) {
  
};
```

>Notice there is no callback (ie. `cb`)