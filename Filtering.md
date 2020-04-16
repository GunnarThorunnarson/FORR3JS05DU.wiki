## Hvernig getum við unnið með sliderUI?

### Undirbúningur:

1. Skilja Array með objecta
2. Skilja Array og array aðferðir
3. Rifja upp að búa til HTML lista eða töflu
4. læra á UISlider safn
5. Fara yfir DOM manipulation aðferðir.

### Hugsanlegar lausnir:

* Að búa til lista eða töflu hvert skipti sem slider gildi breytist. DOM Manipulate aðgerðir eru dýrar

* Að lesa html skrá og bæta við / fjarlægja fremstu og/eða aftöstu raðir í lista eða töflu í JavaScript. DOM fyrispurnir og DOM Manipulate aðgerðir

* Að búa til lista item (li) eða töfluröð fyrir hverja færslu. og nota show/hide með t.d. style.display. DOM óbreytt


## Hvernig vinnum við með síu (filtering)?

### Ein hugsanleg leið:

- Við notum 1 x fylki fyrir gögn 
- Við notum 1 x fylki fyrir framsetningu (html og css template) 
- berum saman gildi sem er lesið úr slider í html við gildi úr array (gögn) í JavaScript.
- birtum listaröð eða töfluröð (búum ekki til aftur) úr framsetningarfylki sem uppfyllir skilyrðin.
	
#### Sýnidæmi með jQuery:
1. [Static Filtering of Data Using forEach()](http://javascriptbook.com/code/c12/filter-foreach.html)
2. [Static Filtering of Data Using filter()](http://javascriptbook.com/code/c12/filter-filter.html) 
3. [Dynamically Filtering an Array](http://javascriptbook.com/code/c12/dynamic-filter.html)
