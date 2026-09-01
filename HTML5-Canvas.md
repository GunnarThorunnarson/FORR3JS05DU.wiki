HTML5 `<canvas>` gerir okkur kleift að teikna og birta grafík á vefsíðu með JavaScript. Við getum notað `<canvas>` til að búa til 2D-grafík, td. teikningar, myndir, leiki og gröf. Einnig er hægt að nota 3D-grafík með WebGL, sem gerir okkur kleift að búa til flóknari 3D-senur, leiki og gagnvirkt myndefni í vafranum.

<details>
<summary>Canvas kóðadæmi</summary>

<br>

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

    ctx.fillStyle = 'rgb(200, 0, 0)';  // rauður fylltur litur
    ctx.fillRect(10, 10, 50, 50);      // rétthyrningur með rauðum fylltum lit
    </script>
</body>
</html>
```
</details>

#### Bjargir:
1. [Creating and resizing your Canvas](https://youtu.be/EO6OkltgudE?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL&t=167) _myndband_
1. [Drawing Elements](https://youtu.be/83L6B13ixQ0?list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL) _myndband_ (rectangles, lines, arcs/circles)
1. [Drawing shapes](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes) _MDN_

---

## Leikjaþróun með HTML5 Canvas

Lestu vel [Develop an HTML5 game](https://spicyyoghurt.com/tutorials/html5-javascript-game-development/develop-a-html5-javascript-game) og skoðaðu svo eftirfarandi:

1. [Kvikun](https://github.com/GunnarThorunnarson/FORR3JS05DU/tree/master/Code/Canvas) _kóðadæmi frá MDN_
1. Collision
   1. [Collision Detection Between Circles](https://www.youtube.com/watch?v=rtBCVe3j_24) _myndband_ 
   1. [Collision (1-n)](https://github.com/GunnarThorunnarson/FORR3JS05DU/blob/master/Code/Leikjagerd/collision_1-n.html) _kóðadæmi_

#### Tutorials (leikir) _ítarefni_
1. [Bouncing balls](https://mdn.github.io/learning-area/javascript/oojs/bouncing-balls/index-finished.html), [vefgrein](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_building_practice) og [kóðaskrár](https://github.com/mdn/learning-area/tree/main/javascript/oojs/bouncing-balls)
1. [HTML5 Canvas and JavaScript Game Tutorial](https://www.youtube.com/watch?v=eI9idPTT0c4&list=PLpPnRKq7eNW16Wq1GQjQjpTo_E0taH0La) 
1. [Franks laboratory](https://www.youtube.com/@Frankslaboratory/featured)

<!--
- [Franks laboratory](https://www.youtube.com/@Frankslaboratory/featured)_
- [Pacman (Chris)](https://www.youtube.com/watch?v=5IMXpp3rohQ&ab_channel=ChrisCourses) og [kóði](https://github.com/chriscourses/pacman) _með **tilemap**_
- [Pacman (Adam)](https://www.youtube.com/watch?v=Tk48dQCdQ3E&ab_channel=CodingWithAdam) og [kóði](https://github.com/CodingWith-Adam/pacman) _með **tilemap**_
-->

<!--
1. [math-based movement](https://www.oreilly.com/library/view/html5-canvas/9781449308032/ch05.html)_
1. [Collision Detection Between Rectangles](https://www.youtube.com/watch?v=r0sy-Cr6WHY) _myndband_ 
1. [Applying styles and colors](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Applying_styles_and_colors)
1. [Transformations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Transformations)
-->

<!--
### Æfingar
1. Teiknaðu Power Pellets í hornum á Canvas.
1. Teiknaðu [Pac-Man](https://www.youtube.com/watch?v=ysG37V_j1Xs).
1. Láttu Pac-Man hreyfast á skjáborði
1. Láttu Pac-Man skoppast frá jaðrinum. 
1. Teiknaðu einn [Ghosts](https://www.youtube.com/watch?v=qP7tcFiKl6w);  Blinky (red), Pinky (pink), Inky (cyan) eða Clyde (orange).
-->