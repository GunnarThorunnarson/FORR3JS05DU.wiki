1. [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
1. [JSON Lint validator](https://jsonlint.com/) til að kanna villur.
1. [Learn JSON in 10 Minutes  _youtube video_](yout-ube.com/watch?v=iiADhChRriM)

<!-- 
1. [JSON sýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/1_JSON/2_JSON_EXAMPLES.json)
-->

### Uppbygging
* key/value parasamband
* key verður að vera með tvöföldum gæsalöppum og vera strengur
* value geta verið; string, numbers, boolean (true/false), array, object, null
* JSON strengir verða að vera með tvöföldum gæsalöppum
* Ekki er hægt að commenta í JSON skrá
* JSON skráarsnið er með .json endingu

### Kóðasýnidæmi

1. [JSON Stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) (serialize) object to string

  ```JavaScript
  // object
  let christmasList = {mike:"Book", jason:"sweater", chelsea:"iPad" }

  // breytum object í JSON string. 
  let christmasListStr = JSON.stringify(christmasList); // "{"mike":"Book","jason":"sweater","chels":"iPad"}"
  ```
1. [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) (deserialize) string to object

```JavaScript
// Breytum JSON string í object
let christmasListObj = JSON.parse(christmasListStr); 

console.log(christmasListObj.mike); // Book
```

<!--
- [JSON og Stringify og Parse aðferðir](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/1_JSON/1_JSON_stingify_parse.js)
-->

---