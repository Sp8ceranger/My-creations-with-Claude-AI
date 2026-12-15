# my-creations-with-Claude-AI

Mes créations avec Claude IA · My creations with Claude AI

**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

---

## 🇫🇷 Français

### Éditeur de matrice LED

[**Ouvrir l'éditeur de matrice LED**](https://claude.ai/artifact/3oxR1C1TVV1f1pbEbNKwxc)

Une page web pour dessiner une image, une animation ou un texte défilant sur une matrice LED, puis récupérer le code Arduino (`.ino`) prêt à copier-coller.

> 🇬🇧 **Version anglaise** : le fichier [`LED_Matrix_Editor_EN.html`](./LED%20Matrix%20Editor/LED_Matrix_Editor_EN.html) se trouve dans le dossier `LED Matrix Editor/`. Ouvre-le, clique sur le bouton de téléchargement, puis ouvre le fichier téléchargé dans Chrome, Edge ou Opera GX.

**Cartes prises en charge**

| Carte | Matrice | Couleurs |
|---|---|---|
| Seeed Studio **XIAO ESP32** (S3, C3, C6…) | Matrice RGB 6×10 (60 WS2812), branchée sur D0 par défaut | Couleur et intensité différentes pour chaque pixel |
| **Arduino UNO R4 WiFi** | Matrice intégrée 12×8 | Une seule couleur (allumé / éteint) |

**Fonctions**

- **Code pour image** : dessin pixel par pixel, palette de couleurs conseillées, gomme, inverser, effacer.
- **Code pour texte** : texte défilant, avec réglage du délai (accents retirés, police 3×5 sur XIAO, 5×7 sur R4).
- **Code pour animation** : plusieurs images (ajouter, dupliquer, supprimer, déplacer), lecture dans la page, durée réglable.
- Luminosité globale, intensité par pixel, câblage en zigzag et choix de la broche (D0 à D10) pour le XIAO.
- Aperçu en direct sur la carte par USB (voir plus bas).
- La liste des **bibliothèques à installer** s'adapte à la carte et au mode choisis.
- Bouton **Copier** pour récupérer tout le code, thème clair / sombre.

**Utilisation**

1. Choisis ta carte, puis le mode (image, texte ou animation).
2. Dessine ou écris ton texte, règle la couleur, la luminosité, le délai.
3. Installe les bibliothèques indiquées dans la carte « Bibliothèques à installer ».
4. Clique sur **Copier**, colle le code dans l'Arduino IDE, puis téléverse-le.

**Bibliothèques et cartes**

| Besoin | Lien |
|---|---|
| Adafruit NeoPixel | <https://github.com/adafruit/Adafruit_NeoPixel> |
| Adafruit GFX Library | <https://github.com/adafruit/Adafruit-GFX-Library> |
| Adafruit NeoMatrix | <https://github.com/adafruit/Adafruit_NeoMatrix> |
| ArduinoGraphics | <https://github.com/arduino-libraries/ArduinoGraphics> |
| Carte « Arduino UNO R4 Boards » | <https://github.com/arduino/ArduinoCore-renesas> |
| Carte « esp32 » (Espressif) | <https://github.com/espressif/arduino-esp32> |

**Voir en direct sur la carte (USB)**

Le bouton « Voir en direct sur la carte » affiche ton dessin sur la matrice pendant que tu le modifies, sans téléverser à chaque fois.

1. Installe une seule fois le **lecteur** (code fourni dans la fenêtre) sur ta carte.
2. Branche la carte en USB, ferme le moniteur série de l'Arduino IDE, puis clique sur « Connecter la carte ».
3. L'image se met à jour toute seule. Pour le texte, clique sur « Envoyer le texte ».

Notes : il faut un navigateur compatible Web Serial (**Chrome, Edge ou Opera GX**, sur ordinateur). Sur le XIAO, active `Outils > USB CDC On Boot > Enabled` avant de téléverser le lecteur. Si la page ouverte depuis le lien refuse l'accès à l'USB, ouvre le fichier HTML directement sur ton ordinateur. Les animations ne sont pas envoyées en direct.

**État du projet**

Projet en cours, créé avec Claude (Anthropic). Le code généré et le mode en direct peuvent demander des ajustements selon ta carte : les retours sont les bienvenus.

---

## 🇬🇧 English

### LED Matrix Editor

The English version is the file [`LED_Matrix_Editor_EN.html`](./LED%20Matrix%20Editor/LED_Matrix_Editor_EN.html) in the `LED Matrix Editor/` folder.

**How to open it:** GitHub shows `.html` files as code, so open the file, click the download button, then open the downloaded file in Chrome, Edge or Opera GX.

> 🇫🇷 The page hosted online (link below) is in French only.
> [Open the French version](https://claude.ai/artifact/3oxR1C1TVV1f1pbEbNKwxc)

A web page to draw an image, an animation or a scrolling text on an LED matrix, then get the Arduino (`.ino`) code ready to copy and paste.

**Supported boards**

| Board | Matrix | Colors |
|---|---|---|
| Seeed Studio **XIAO ESP32** (S3, C3, C6…) | 6×10 RGB matrix (60 WS2812), connected to D0 by default | Different color and intensity for each pixel |
| **Arduino UNO R4 WiFi** | Built-in 12×8 matrix | Single color (on / off) |

**Features**

- **Image code**: pixel-by-pixel drawing, suggested color palette, eraser, invert, clear.
- **Text code**: scrolling text with adjustable delay (accents are removed; 3×5 font on XIAO, 5×7 on R4).
- **Animation code**: several frames (add, duplicate, delete, move), playback in the page, adjustable frame duration.
- Global brightness, per-pixel intensity, zigzag wiring and pin selection (D0 to D10) for the XIAO.
- Live preview on the board over USB (see below).
- The list of **libraries to install** adapts to the selected board and mode.
- **Copy** button for the whole code, light / dark theme.

**How to use**

1. Pick your board, then the mode (image, text or animation).
2. Draw or type your text, then set the color, brightness and delay.
3. Install the libraries listed in the "Libraries to install" card.
4. Click **Copy**, paste the code into the Arduino IDE, then upload it.

**Libraries and boards**

| Need | Link |
|---|---|
| Adafruit NeoPixel | <https://github.com/adafruit/Adafruit_NeoPixel> |
| Adafruit GFX Library | <https://github.com/adafruit/Adafruit-GFX-Library> |
| Adafruit NeoMatrix | <https://github.com/adafruit/Adafruit_NeoMatrix> |
| ArduinoGraphics | <https://github.com/arduino-libraries/ArduinoGraphics> |
| "Arduino UNO R4 Boards" package | <https://github.com/arduino/ArduinoCore-renesas> |
| "esp32" package (Espressif) | <https://github.com/espressif/arduino-esp32> |

**Live view on the board (USB)**

The "Live view on the board" button shows your drawing on the matrix while you edit it, without uploading every time.

1. Install the **loader** (code provided in the window) on your board once.
2. Plug in the board over USB, close the Arduino IDE serial monitor, then click "Connect the board".
3. The image updates automatically. For text, click "Send text".

Notes: you need a Web Serial compatible browser (**Chrome, Edge or Opera GX**, on a computer). On the XIAO, enable `Tools > USB CDC On Boot > Enabled` before uploading the loader. Animations are not sent live.

**Project status**

Work in progress, made with Claude (Anthropic). The generated code and the live mode may need adjustments depending on your board: feedback is welcome.
