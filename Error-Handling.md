### Types of Error in Node.js
* Operational error: It represents runtime errors which can be predicted and should be handled properly. It does not mean application has bugs. Some examples include: `out of memory`, missing parameters in API endpoint` etc.

* Programmer error: It represents unexpected bug in the program. It implies the application itself has bugs. An example would be trying to access property of an object which does not exists. When such error occur, it is ideal to restart the application.

![Node Error Handing Workflow](https://bs-uploads.toptal.io/blackfish-uploads/uploaded_file/file/270782/image-1591684414699.js_error_handling_Lina_In-Article-90b1396ab45c0d7c4fc5dd7f8c9b481b.png)

Ref: https://www.toptal.com/nodejs/node-js-error-handling

**Testing Programmer error**

```js
app.get('/crash', function() {
  process.nextTick(function () {
    throw new Error;
  });
})
```

This error would trigger the following:

```js
process.on('uncaughtException', (error: Error) => {
   // Handle error
});
```