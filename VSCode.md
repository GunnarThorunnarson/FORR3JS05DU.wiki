### Að keyra JavaScript í VS Code
Við þurfum að hafa [Node.js](https://nodejs.org/en/) í tölvunni, með honum fylgir [npm](https://www.npmjs.com/) (eins og pip er fyrir python) sem er package manager. Náðu í **_code runner_** extension og smelltu á play takkann í hægra efra horni í VS Code. <br>
<!-- Önnur leið er að nota terminal í VS Code `node skráarheiti.js` -->

---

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

