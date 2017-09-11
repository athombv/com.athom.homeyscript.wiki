```js
// my script to use Tokens and Tags in a HomeyScript
let allTokens = await Homey.flow.getTokens();
//console.log( allTokens );
_.forEach(allTokens, token => {
   if (token.id.indexOf( 'Example')  === 0)  { 
       console.log( '-=-=- The id and Value Token: ' );
       console.log( token.id );
       console.log( token.value );
       console.log( '-=-=- The Complete Token: ' );
       console.log( token );}
})
return true
```
The Result with three preset examples was:

```
-=-=- The id and Value Token: 
ExampleTTag
Example textual Value 
-=-=- The Complete Token: 
{ uri: 'homey:manager:logic',
  id: 'ExampleTTag',
  title: 'ExampleTTag',
  type: 'string',
  value: 'Example textual Value ',
  uriObj: 
   { type: 'manager',
     id: 'logic',
     icon: '/manager/logic/assets/icon.svg',
     name: 'Logic' } }
-=-=- The id and Value Token: 
ExampleNTag
1337
-=-=- The Complete Token: 
{ uri: 'homey:manager:logic',
  id: 'ExampleNTag',
  title: 'ExampleNTag',
  type: 'number',
  value: 1337,
  uriObj: 
   { type: 'manager',
     id: 'logic',
     icon: '/manager/logic/assets/icon.svg',
     name: 'Logic' } }
-=-=- The id and Value Token: 
ExampleBLString
Example Better Logic String Variable
-=-=- The Complete Token: 
{ uri: 'homey:app:net.i-dev.betterlogic',
  id: 'ExampleBLString',
  title: 'ExampleBLString',
  type: 'string',
  value: 'Example Better Logic String Variable',
  uriObj: 
   { type: 'app',
     id: 'net.i-dev.betterlogic',
     icon: '/app/net.i-dev.betterlogic/assets/icon.svg',
     name: 'Better Logic' } }

----------------
Script returned:
 true
```