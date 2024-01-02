
### Að keyra JavaScript skrá í vafra (þurfum html skrá)
1. Búðu til JavaScript skrá og gefðu henni heiti t.d. `app.js`
1. Búðu til html skrá t.d. `index.html` og vísaðu á JavaScript skránna `app.js` neðst í html með að nota tagið `<script>`.
1. Opnaðu html skránna í vafra með að tvísmella á hana eða með því að nota `open in Browser` extension.
<!-- - Að sjá html í VS Code þá er hægt að nota `html preview` extension (virkar ekki með Canvas). -->

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dæmi</title>
</head>
<body>
  <!-- áður en þú lokar body taginu þá sækjum við  JavaScript skránna, app.js -->
  <script src="app.js"></script>
</body>
</html>
```

---

### Canvas sýnidæmi 

```HTML
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <title>Canvas sýnidæmi</title>
    <meta name='viewport' content='width=device-width, initial-scale=1'>  
</head>
<body>
    <!-- breyttu breidd og hæð -->
    <canvas id="tutorial" width="150" height="150"></canvas>
    
    <script>
    // canvas er breyta sem geymir vísun á <canvas> í html skrá.
    let canvas = document.getElementById('tutorial');
    let ctx = canvas.getContext('2d');

    // rauður fylltur litur
    ctx.fillStyle = 'rgb(200, 0, 0)';

    // rétthyrningur með rauðum fylltum lit
    ctx.fillRect(10, 10, 50, 50);
    </script>
</body>
</html>

```
Sjá nánar [Halló heimur með JavaScript í HTML](https://javascript.info/hello-world)


---

### Að teikna í Canvas 

- vefgreinar
   1. [Drawing shapes](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes) _(sleppa `Path2D` og `SVG paths`)_
   1. [Applying styles and colors](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Applying_styles_and_colors)
   1. [Transformations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Transformations)
- myndbönd
   1. [Creating and resizing your Canvas](https://youtu.be/EO6OkltgudE?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)
   1. [Drawing Elements](https://youtu.be/83L6B13ixQ0?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL)

---

### Animation og collision

1. [Kóðasýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/tree/master/Code/Leikjagerd) _byggt á vefgrein [Animations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Advanced_animations)_
1. [Collision Detection Between Circles](https://www.youtube.com/watch?v=rtBCVe3j_24) _myndband_
1. [Collision Detection and physics](https://spicyyoghurt.com/tutorials/html5-javascript-game-development/collision-detection-physics) _vefgrein_


<!--
1. [Basic animation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Basic_animations) _vefgrein (sleppa kóðasýnidæmum)_
1. [Collision Detection Between Rectangles](https://www.youtube.com/watch?v=r0sy-Cr6WHY) _myndband_
1. _Ítarefni: [math-based movement](https://www.oreilly.com/library/view/html5-canvas/9781449308032/ch05.html)_

-->

___

<!--
### Æfingar

1. Teiknaðu Power Pellets í hornum á Canvas.
1. Teiknaðu [Pac-Man](https://www.youtube.com/watch?v=ysG37V_j1Xs).
1. Láttu Pac-Man hreyfast á skjáborði
1. Láttu Pac-Man skoppast frá jaðrinum. 
1. Teiknaðu einn [Ghosts](https://www.youtube.com/watch?v=qP7tcFiKl6w);  Blinky (red), Pinky (pink), Inky (cyan) eða Clyde (orange).
-->
