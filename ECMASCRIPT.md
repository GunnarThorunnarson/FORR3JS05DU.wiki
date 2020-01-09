### Spurningar og dæmi frá kennara
[Svör og lausnir](https://github.com/GunnarThorunnarson/FORR3JS05DU/wiki/ECMASCRIPT_lausnir)

#### Grunnatriði í málskipan
1. Hvað er null og undefined?
1. Hvað gerir 'use strict' í JavaScript kóða?
1. Hver er munurinn á let, var og const?
1. Endurskrifaðu eftirfarandi kóða með for lykkjunni.
  ```javascript
let x = 9;
while (x >= 1) {
    console.log("hello " + x);
    x = x - 1;
}
  ```
1. Útskýrðu variable scope. 

Scope segir til um hvaða breytur eru aðgengilegar hvar í forritinu. Hvert nýtt fall býr til sitt eigið scope og breytur sem eru skilgreindar inni í fallinu eru ekki aðgengilegar fyrir utan það, séu þær skilgreindar með let eða var. 

1. Hvað er hoisting í JavaScript, komdu með dæmi? 
Hoisting er sú hegðun þýðandans að skilgreiningar á föllum og breytum eru “togaðar” upp eins langt og hægt er

1. Hvað gerist þegar ég gleymi að skilgreina breytu með var? Útskýrðu hvað gerist 
```javascript
age = '30'; 
console.log(age); 
 ```
Ef að “use strict” er við gildi þá kemur villa. ReferenceError: Can't find variable: age. Ef ekki, þá kemur engin villa, en breytan er skilgreind sem global af JS þýðanda fyrir keyrslu. Nánar tiltekið þá verður breytan hluti af window-hlutnum og er aðgengileg hvar sem er í kóðanum. window.age er þá til, og inniheldur ‘30’. 

1. Hvað er call stack og hvað er heap? 

Stack og heap eru notuð fyrir úthlutun minnis. Stafli er static safn, en hrúga er dynamic. Stafli er LIFO (Last In, First Out) safn, sem þýðir að það sem er tekið af staflanum er alltaf “efsta” blokkin á honum. Blokkir í hrúgu hafa engin tengsl hvor við aðra.

Call stack geymir hvaða skipanir er verið að framkvæma. Þeim er bætt á þegar framkvæmd á sér stað, tekið af þegar þeim er lokið.

Heap geymir hluti eins og gildi, breytur, föll og objecta. Og lifir meðan forrit er í keyrslu (vafragluggi er opinn)

1. Hvað er Template literals? komdu með dæmi! 
Template literals (TL) er nýtt form strengja í JavaScript. Þau nota backticks í stað gæsalappa. TL hefur þá strax þann kost að ekki þurfi að escape-a einfaldar eða tvöfaldar gæsalappir í texta. TL styður strengi sem eru í mörgum línum – sem einfaldar t.d. HTML-generation. TL styður líka segðir í forminu ${segð}. 

Einfalt dæmi:
```javascript
let foo = ‘bar’;
console.log(look at that mars-${foo}!); // “Look at that mars-bar!” 
```
Segð getur líka verið t.d. ${5*3} eða hvaða önnur slík segð sem er.

#### Föll (væntanlegt)