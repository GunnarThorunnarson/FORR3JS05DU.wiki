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

### Animation

1. [Basic animation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Basic_animations) _vefgrein (sleppa kóðasýnidæmum)_
1. [Kóðasýnidæmi](https://github.com/GunnarThorunnarson/FORR3JS05DU/tree/master/Code/Leikjagerd) _byggt á [Advanced Animations](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Advanced_animations)_

___


### Æfingar

#### 1. Canvas elements 

1. Teiknaðu [Pac-Man](https://en.wikipedia.org/wiki/Pac-Man) dots.
1. Teiknaðu Pac-Man Power Pellets.

---

#### 2. Canvas drawings 

1. Teiknaðu [Pac-Man](https://www.youtube.com/watch?v=ysG37V_j1Xs).
1. Teiknaðu einn [Ghosts](https://www.youtube.com/watch?v=qP7tcFiKl6w);  Blinky (red), Pinky (pink), Inky (cyan) eða Clyde (orange).

---
  
#### 3. Canvas animation 

1. Láttu Pac-Man hreyfast á skjáborði
1. hann á að skoppast frá jaðrinum. 