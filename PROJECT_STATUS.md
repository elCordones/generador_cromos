# Eco-Duel: Generador de Cromos Educatius - Estat i Documentació

## 1. Descripció i Especificacions del Projecte
- **Objectiu principal**: Aplicació web interactiva per a l'aula que permet als alumnes dissenyar i exportar cromos educatius personalitzats de flora i fauna (nivells tròfics, conservació, dieta, hàbitat, activitat i dades curioses) per fomentar la gamificació en l'aprenentatge de les Ciències Naturals.
- **Públic destinatari / Usuaris**: Alumnat i docents de Primària, Secundària (ESO) i Batxillerat / FP Bàsica (amb selector de col·lecció per curs i opció personalitzada).
- **Stack tecnològic**:
  - **HTML5 / CSS3**: Maquetació responsiva amb variables CSS (`:root` i `[data-theme="dark"]`) per a tema clar/fosc i estils diferenciats per a Fauna i Flora.
  - **JavaScript (ES6+)**: Manipulació del DOM, traduccions multiidioma (`ca`, `es`, `en`), persistència local amb `localStorage` (`ecoDuelData`) i càrrega d'imatges del dispositiu.
  - **Llibreries externes (CDN)**: Font Awesome 6.4.0, Google Fonts (`Nunito`) i `html2canvas` 1.4.1 per renderitzar el cromo en PNG.
- **Arquitectura i fitxers clau**:
  - `index.html`: Estructura de l'editor lateral (`.controls`), àrea de previsualització del cromo (`.preview-area` / `#card-preview`) i peu amb llicències (AGPL v3 i CC BY-SA 4.0).
  - `style.css`: Sistema de disseny, variables de tema clar/fosc, colors de carta Fauna/Flora i estils responsius.
  - `app.js`: Diccionaris de traducció (`translations`), gestió de selectors dinàmics i personalitzats, actualització en temps real de la vista prèvia (`updateCard()`), exportació PNG (`downloadCard()`, `copyCard()`), auto-guardat (`saveToLocal()`, `loadFromLocal()`) i reinici (`resetCard()`).
  - `Readme.md`: Documentació general del projecte, funcionalitats i objectius pedagògics.
  - `screenshot_app.png`: Captura de pantalla de l'aplicació referenciada al `Readme.md`.

## 2. Estat Actual i Punt de Control (Darrera sessió: 2026-03-09)
- **Estat general**: Funcional (aplicació web estàtica completa sense dependències de servidor ni procés de compilació).
- **Funcionalitats completades**:
  - [x] Editor complet de cromos amb selector de tipus (**Fauna** / **Flora**) i etiqueta dinàmica de Velocitat / Dispersió.
  - [x] Taxonomia i selectors dinàmics (grup/família, nivell tròfic, raresa/conservació, dieta/tipus, hàbitat, activitat i col·lecció del curs) amb camps de text personalitzats per a grup i col·lecció.
  - [x] Càrrega d'imatge local i previsualització en directe del cromo.
  - [x] Multiidioma complet en català (`ca`), castellà (`es`) i anglès (`en`).
  - [x] Mode clar / fosc (`toggleTheme()`).
  - [x] Exportació amb `html2canvas` mitjançant descàrrega en PNG (`downloadCard()`) i còpia al porta-retalls (`copyCard()`).
  - [x] Auto-guardat al navegador amb `localStorage` (`ecoDuelData`) i botó de reinici (`resetCard()`).
- **Punt exacte on ens hem quedat**:
  - El repositori Git local conté dos commits del `2026-03-09` (`e091e52` amb la pujada inicial de `index.html`, `style.css`, `app.js`, `Readme.md` i `screenshot_app.png`, i `050c08f` amb ampliacions a `app.js` i ajustos a `index.html`). L'arbre de treball es troba net i sense canvis pendents.
- **Decisions tècniques i incidències conegudes**:
  - Aplicació 100% client-side executada directament obrint `index.html`, sense backend.
  - Tant `index.html` com `Readme.md` enllacen a `LICENSE.txt` (AGPL v3), però aquest fitxer no existeix actualment al directori del projecte.
  - El peu de pàgina de `index.html` indica `© David Cordones 2026`, mentre que `Readme.md` indica `David Cordones (2025)`.

## 3. Full de Ruta d'Implementació (Roadmap / Propers Passos)
- **Tasques immediates per a la següent sessió**:
  - [ ] Afegir el fitxer `LICENSE.txt` (GNU AGPL v3) a l'arrel del projecte perquè coincideixi amb els enllaços de `index.html` i `Readme.md`.
  - [ ] Unificar l'any d'autoria entre `Readme.md` (2025) i `index.html` (2026).
- **Millores futures i backlog**:
  - [ ] Valorar la possibilitat de desar o gestionar una col·lecció de múltiples cromos (galeria o exportació en lot per a impressió).
  - [ ] Verificar el comportament de `copyCard()` (Clipboard API) en diferents navegadors i entorns locals (`file://` vs HTTPS).
