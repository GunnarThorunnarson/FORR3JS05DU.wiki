## Verkefni 3 (Day30)

- **Vægi:** 10% af heildareinkunn
- **Viðfangsefni:** DOM og Events

---

### Hluti 1: Undirbúningur heima 

Skoðaðu vel **Day 30: Whack A Mole** í [30 Day Vanilla JS Coding Challenge](https://javascript30.com/), [kóðaskráin á GitHub](https://github.com/wesbos/JavaScript30/tree/master/30%20-%20Whack%20A%20Mole). 

Þitt verkefni er að kryfja kóðann og skilja nákvæmlega hvernig hann virkar. Markmið heimaverkefnisins er að þú mætir í tíma með góðan skilning á því hvernig tímastillingar (`setTimeout`), slembistærðir (`Math.random`) og atburðir (eins og smellir) vinna saman.

Dæmi um spurningar til að spyrja gervigreindina heima:
- "Geturðu útskýrt línu fyrir línu hvernig JavaScript kóðinn í Day 30 virkar?"
- "Hvernig virkar rökfræðin á bak við `randomTime` og `randomHole` föllin í Day 30 Whack A Mole?"
- "Hvað gerir `e.isTrusted` í `bonk` fallinu og hvers vegna er mikilvægt að nota það í þessum leik?"

---

### Hluti 2: Tímaverkefni

- **Tími:** 50 mínútur.
- **Ritill:** [Sublime Text](https://www.sublimetext.com/) (eða annar ritill sem kennari hefur samþykkt sem hefur ekki AI).
- **Hjálpargögn:** Internetið (t.d. efni áfangans, MDN) er leyfilegt til að fletta upp aðgerðum.
- ⚠️ **Öll notkun á gervigreind er stranglega bönnuð og stíft eftirlit verður í stofunni.**
  
Þú átt að bæta við nýrri virkni við _**Day 30: Whack A Mole**_ sem þú færð að vita af í tímanum. <br>
Kóðinn á að keyra án þess að skemma upprunalegu virknina (leikurinn á að virka og telja stig eins og áður).

---

### Tímaverkefnið: 

1. **Smíða leikborðið með JavaScript (60%):** Fjarlægðu allar 6 holurnar (`<div class="hole">...</div>`) úr upprunalegu HTML skránni. Búðu til JavaScript fall sem keyrir um leið og síðan opnast. Þetta fall á að nota `document.createElement()` (eða `innerHTML`) til að búa til nýjar 6 holur með moldvörpum inn í og bæta þeim við í `<div class="game">`. Leikurinn á að virka nákvæmlega eins og áður eftir þessa breytingu. 
2. **Bæta við holu-takki (40%):** Búðu til takka (button) ofan við eða við hliðina á leikborðinu sem stendur á "Bæta við holu". Í hvert sinn sem smellt er á hann, á JavaScript að búa til *eina nýja* holu (með sömu DOM aðferðum og í skrefi 1) og bæta henni aftast í leikborðið. Gættu þess að nýja holan lendi inni í NodeListanum (`holes` breytunni) svo að moldvörpur geti birst í henni! 
   
**Vísbending:** 
- Þegar þú smíðar nýja holu í skrefi 2 þarftu að muna að uppfæra eða sækja aftur `holes` og `moles` breyturnar (sem nota `querySelectorAll`) svo að nýju holurnar séu teknar með í leiknum, og setja event listener fyrir smell (`click`) á nýju moldvörpuna.

---

### Skil  
Skilaðu zip skrá í Canvas með öllum skrám.
