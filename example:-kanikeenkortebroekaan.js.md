```js
// kan ik een korte broek aan?

let response = await fetch('http://www.kanikeenkortebroekaan.nl/');
if(!response.ok) throw new Error('Failed to query');

let html = await response.text();

let result = html.match(/\<body class="([a-z]+)"\>/);
log(result[0]);

return result[1] === 'ja';
```