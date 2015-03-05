#tldr

1. `slc loopback:boot-script [hello]
2. Choose `async` or `sync`
3. Your file will be generated as `/server/boot/hello.js`

#What
The generator creates an asynchronous or synchronous boot script skeleton file in `/server/boot`.

#Why
To prevent users from having to write boilerplate code each time they want a boot script.

#How

```
slc loopback:boot-script [your-script-name]
```

If you do not provide a script name, you will be prompted to provide one. Next, you will be prompted to choose `async` or `sync` for the type of boot script to generate. Once you answer these two questions, a script will be generated in `/server/boot` as `your-script-name.js` (ie. a boot script named `hello` will be generated as `/server/boot/hello.js`.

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