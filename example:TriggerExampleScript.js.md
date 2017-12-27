```js
// my Trigger ExampleScript from other Script
// first script: TriggerExampleScript.js
let HomeyScript = await Homey.apps.getApp({ id: 'com.athom.homeyscript' } );
// your script name to execute without .js
let ScriptToRun =  'ExampleScript';
HomeyScript.apiPost('script/'+ScriptToRun+'/run',  ['Hello ', 'World ', 'of HomeyScript!']);
// At the moment it is not yet possible to trigger scripts with Arguments from teh Flows!

// Second Script: ExampleScript.js
console.log(args);
console.log(__script_id__);
// The name ExampleScript (without .js)
console.log(__filename__ );
// The Filename on Homey / in the Editor:  ExampleScript.js
// Above can be triggered to run from browser logged on to Homey (With your Bearer Token in a Cookie):
// api( 'Post', 'app/com.athom.homeyscript/script/ExampleScript/run', ['Hello' , 'World! from Chrome Console']);
return true
```