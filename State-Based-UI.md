Staða (state) eru gögn á ákveðnum tímapunkti, þe. núverandi staða á gögnunum þínum. Þú notar JavaScript til að búa til DOM byggt á núverandi gagnastöðu. Út frá gögnum þá á DOM að líta ákveðið út. Síðan er uppsetning (layout) uppfærð (render) í html.
Sjá nánar [State based UI vs. manual DOM manipulation](https://gomakethings.com/state-based-ui-vs.-manual-dom-manipulation/) ásamt [kóðadæmi](https://codepen.io/cferdinandi/pen/yZgQyY).


### Með state-based UI nálgun þurfum við þrjá hluti:


1. Data object, þar sem við geymum gögnin okkar.	
```JavaScript
let data = {
     listItems: [
         'Veterinarian',
         'Beach Bum',
	 'Web Developer'
     ]
};
```
1. Template þ.e. hvernig viðmót (UI) er byggt á mismunandi stöðu gagna. Notaðu [template literals](https://gomakethings.com/template-literals-in-vanilla-js/) og [Ternary Operators](https://gomakethings.com/ternary-operators/)
1. Fall til að rendera template í DOM (html síðu) _(fara skal með gát með notkun á `InnerHTML`)_.


Sjá nánari skýringar í greininni [State-based UI with JS](https://gomakethings.com/state-based-ui-with-vanilla-js/) ásamt [kóðadæmi](https://codepen.io/cferdinandi/pen/exvbwP).  

_Ítarefni: [How to create a state-based UI component](https://gomakethings.com/how-to-create-a-state-based-ui-component-with-vanilla-js/)_

<!--
#### Sanitize and cross-siting scripting
Whenever strings are converted to DOM (through whatever method) it has to be checked thoroughly to make sure they are safe. 
In general, converting strings to DOM is not a good idea. The better way is to us use `textContent` and `append` methods.
-->


