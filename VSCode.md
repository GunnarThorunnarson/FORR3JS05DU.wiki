#### Að keyra JavaScript í VS Code
Við þurfum að hafa [Node.js](https://nodejs.org/en/) í tölvunni, með honum fylgir [npm](https://www.npmjs.com/) (ein sog pip er fyrir python) sem er package manager. Náðu í `code runner` extension og smelltu á play takkann í hægra efra horni í VS Code.

<!--
- Önnur leið er að nota `terminal`:
  1. Búðu til JavaScript skrá t.d.`app.js`
  1. Click View → terminal
  1. í terminal skaltu fara í möppuna sem inniheldur JavaScript skránna.
  1. Type: `node YourFileName.js`
-->

---

#### Að keyra JavaScript skrá í vafra þá þarf að hafa einnig html skrá.
1. Búðu til JavaScript skrá og gefðu henni heiti t.d. `app.js`
1. Búðu til html skrá t.d. `index.html` og vísaðu á JavaScript skránna `app.js` með html að nota tagið `<script>`
1. Opnaðu html skránna í vafra.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
  <script src="app.js"></script>
</body>
</html>
```

---
<!--
#### Að skoða HTML + JavaScript með VS Code
- [Live Preview](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server) extension er innbyggt.
<!--
- Að opna html skrá í vafra frá VS Code þá þarf extension t.d; `view in Browser`, `open-in-browser` eða `Live Server`. 
- Að sjá html í VS Code þá er hægt að nota `html preview` extension í VS code.
-->

---

#### JavaScript stuðningur í VSCode

- [Using console.log() debugging in Visual Studio Code](https://christianheilmann.com/2021/07/30/using-console-log-debugging-in-visual-studio-code/)
- [JavaScript in Visual Studio Code](https://code.visualstudio.com/docs/languages/javascript)

-->