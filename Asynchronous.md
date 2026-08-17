
Við getum notað [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) til að sækja gögn t.d. [JSON](https://github.com/GunnarThorunnarson/FORR3JS05DU/wiki/JSON) skrá með http request og asynchronous án þess að endurhlaða (reload) vefsíðunni. Með Asynchronous aðgerðum þá getur forritið haldið áfram að keyra á meðan beðið er eftir svari, og komið þannig í veg fyrir að það frjósi. fetch() aðferðin skilar Loforði (e. Promise), og er async/await almennt notuð til að meðhöndla þessar ósamstilltu aðgerðir og nálgast gögnin úr svarinu á snyrtilegri og læsilegri hátt, [kóðasýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Code/async.html).


**Ath:** Fetch sækir ekki JSON skrá í tölvunni þinni nema þú notar local server eins og [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) (extension í VSCode). <br>


1. [Async/await](https://www.javascripttutorial.net/javascript-async-await/) _(vefgrein)_
1. [Fetch API](https://www.javascripttutorial.net/javascript-fetch-api/)  _(vefgrein)_
1. [Day 6: AJAX Type Ahead (filter, fetch, callback, promise)](https://javascript30.com/) (myndband tutorial)

<!-- https://javascript.info/async-await -->

<br>
<!--
> [Callbacks vs Promises vs Async/Await: The Ultimate Guide to Asynchronous Javascript](https://dev.to/shubhamtiwari909/callbacks-vs-promises-vs-asyncawait-the-ultimate-guide-to-asynchronous-javascript-1j5n)
-->
<!--
- [Fetch með .then](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/2_SaekjaJSONYfirNetid/synidaemi.fetch_promise_json.html)  (kóðasýnidæmi)

1. [Að færa JSON gögn í fylki](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/3_vinna_med_fylkimedobjectum(vinnsla)/nyttfylki.html)

#### Að hýsa JSON á Github (_ekki gera í verkefni 5_)
Þú getur notað [Gist](https://www.liquidweb.com/kb/little-known-ways-to-utilize-github-gists/) á Github til að hýsa JSON (max 60 request pr klst nema notað sé token). Vistaðu skránna með .JSON sniðmáti, veldu `raw` og afritaðu vefslóð (url). Sjá einnig [3 ways to get data from GitHub Gists](https://miguelpiedrafita.com/github-gists) og [Að sækja JSON hýst með Gist á Github](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/FetchJsonGist.html)
-->

<!-- 
- [Promises](https://www.javascripttutorial.net/es6/javascript-promises/) _(vefgrein)_
- [NodeJS](https://jasonwatmore.com/post/2016/06/22/nodejs-setup-simple-http-server-local-web-server).
- [Að birta JSON gögn með for lykkju](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/efnistok/3_vinna_med_fylkimedobjectum(vinnsla)/forlykkja.html)
- [Fetching data from the server](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data). 
-->

---

<!-- 
## Modules
- [Modules (export, import)](https://www.javascripttutorial.net/#:~:text=an%20async%20generator.-,Section%2011.%20Modules,-Modules%20%E2%80%93%20learn%20how)
-->