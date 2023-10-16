1. [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
1. [JSON sýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/1_JSON/2_JSON_EXAMPLES.json)
1. [JSON Lint validator](https://jsonlint.com/) til að kanna villur.
1. [Learn JSON in 10 Minutes  _youtube video_](https://www.youtube.com/watch?v=iiADhChRriM)

#### Uppbygging
* key/value parasamband
* key verður að vera með tvöföldum gæsalöppum og vera strengur
* value geta verið; string, numbers, boolean (true/false), array, object, null
* JSON strengir verða að vera með tvöföldum gæsalöppum
* {}, Slaufusvigi eru utan um JSON object og innri objecta 
* JSON hefur ekki föll
* JSON skráarsnið er með .json endingu, MIME type fyrir JSON text er "application/json"
* Ekki er hægt að commenta í JSON skrá


#### Kóðasýnidæmi

1. [JSON Stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) (Serialize) Object to string

```JavaScript
	
	// JavaScript object
	let christmasList = {mike:"Book", jason:"sweater", chelsea:"iPad" }

	// breytum JS object í JSON streng. 
	// We cannot access the properties with dot notation (like christmasListStr.mike)
	let christmasListStr = JSON.stringify(christmasList); // "{"mike":"Book","jason":"sweater","chels":"iPad"}"

	// Skoðum object í console
	console.log(christmasList);

	// Skoðum JSON streng í console
	console.log(christmasListStr);
```
1. [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)

```JavaScript
// Deserialize (JSON.parse) JSON String to object

	// Let’s convert it to an JavaScript object
	let christmasListObj = JSON.parse(christmasListStr); 

	// Now that it is an object, we use dot notation
	console.log(christmasListObj.mike); // Book

       // To print a stringified object with formatting, add "null" and "4" as parameters:
       console.log(JSON.stringify (christmasList, null, 4));
```
<!--
- [JSON og Stringify og Parse aðferðir](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/1_JSON/1_JSON_stingify_parse.js)
-->

---