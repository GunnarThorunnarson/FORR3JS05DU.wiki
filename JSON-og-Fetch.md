## JSON
1. [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
1. [JSON sýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/1_JSON/2_JSON_EXAMPLES.json)
1. [JSON Lint validator](https://jsonlint.com/) til að kanna villur.
1. [Learn JSON in 10 Minutes  _youtube video_](https://www.youtube.com/watch?v=iiADhChRriM)

#### Uppbygging
* key/value parasamband
* key verður að vera með tvöföldum gæsalöppum og vera strengur
* value geta verið; String,numbers (Double, Float), Boolean (true/false), Array, object, null
* JSON strengir verða að vera með tvöföldum gæsalöppum
* {}, Slaufusvigi eru utan um JSON object og innri objecta 
* [], hornklofi er utan um fylki
* JSON hefur ekki föll
* JSON skráarsnið er með .json endingu, MIME type fyrir JSON text er "application/json"
* Ekki hægt að commenta í JSON skrá
* JSON í JS skrá er í formi strengs.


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

## Fetch API

Fetch er notað til að sækja t.d. JSON skrá yfir netið. 

- [Fetching data from the server (vefgrein)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data).
- [Fetch API](https://www.javascripttutorial.net/javascript-fetch-api/)
- [Async/await](https://javascript.info/async-await)

Fetch sækir ekki JSON skrá í tölvunni þinni nema þú notar local server einsog t.d. [NodeJS - a Simple HTTP Server](https://jasonwatmore.com/post/2016/06/22/nodejs-setup-simple-http-server-local-web-server) eða [Live Server (extension í VSCode)](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer). <br>
Þú getur einnig notað t.d. [Gist](https://www.liquidweb.com/kb/little-known-ways-to-utilize-github-gists/) á Github til að hýsa JSON (max 60 request pr klst nema notað sé token). Vistaðu skránna með .JSON sniðmáti, veldu `raw` og afritaðu vefslóð (url). Sjá einnig [3 ways to get data from GitHub Gists](https://miguelpiedrafita.com/github-gists).

#### Kóðasýnidæmi
1. [Day 6: AJAX Type Ahead (filter, fetch, callback, promise)](https://javascript30.com/)
1. [Fetch: Að sækja JSON hýst með Gist á Github](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/FetchJsonGist.html)
1. [Fetch og promise](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/2_SaekjaJSONYfirNetid/synidaemi.fetch_promise_json.html)
1. [Að birta JSON gögn með for lykkju](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/3_vinna_med_fylkimedobjectum(vinnsla)/forlykkja.html)
1. [Að færa JSON gögn í fylki](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/3_vinna_med_fylkimedobjectum(vinnsla)/nyttfylki.html)
