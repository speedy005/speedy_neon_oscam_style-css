# ⚡ Speedy OSCam WebIF 3D – Theme Collection

**NEON · INFERNO X · PHANTOM X — OSCAM CONTROL CENTER**

![Speedy Neon WebIF 3D – design preview](speedy-neon-preview.png)

*Design preview with illustrative status and log data / Designvorschau mit beispielhaften Status- und Logdaten.*

[🇩🇪 Deutsch](#-deutsch) · [🇬🇧 English](#-english)

---

## 🇩🇪 Deutsch

**Dein OSCam. Deine Farben. Dein Style.**

Verwandle dein OSCam-WebIF in eine futuristische Kommandozentrale mit 3D-Chrom-Banner, leuchtenden Neon-Akzenten und dunklen Metallic-Oberflächen. Alles in einer einzigen CSS-Datei – ohne Änderungen am OSCam-Quellcode.

### Drei Designs – drei Persönlichkeiten

| Design | Farbwelt | CSS-Datei |
|---|---|---|
| ⚡ Neon 3D | Cyan, Orange, Chrom | [speedy_neon.css](speedy_neon.css) |
| 🔥 Inferno X | Lava-Rot, Feuer-Orange, dunkles Metall | [speedy_inferno_x.css](speedy_inferno_x.css) |
| 💜 Phantom X | Neon-Violett, Magenta, Titan-Chrom | [speedy_phantom_x.css](speedy_phantom_x.css) |

Jedes Design besitzt ein eigenes eingebettetes Banner und eine eigene Farbpalette. Es wird jeweils nur eine CSS-Datei benötigt.

### Highlights

- Drei futuristische Designs mit individuellen Bannern und Leuchteffekten
- Moderne 3D-Menüs, Buttons, Tabellen und Tooltips
- Zentral einstellbare Designfarben mit deutschen Kommentaren
- Schwarze Live- und Status-Log-Fenster mit separat einstellbarer Schriftfarbe
- Integriertes DVBAPI-Protokoll-Icon mit einstellbarer Größe und erhaltenem Enigma2-Tooltip bei unterstützter HTML-Struktur
- Responsive Gestaltung für HD, FHD, WQHD, 4K und Mobilgeräte
- Banner und DVBAPI-Bild direkt in der CSS eingebettet

### Globales Layout-Update

Alle drei Designs enthalten den erweiterten Layout-Fix: flexible Button-, Tabellen- und Formularhöhen, korrigierte Eingabe- und Auswahlfelder, vertikales Scrollen sowie eine Fußleiste im normalen Seitenfluss. Dadurch sollen insbesondere Save- und Reset-Buttons auch bei kleinen Browserfenstern vollständig erreichbar bleiben.

### Installation

1. Die gewünschte CSS-Datei auf den Receiver oder OSCam-Server kopieren.
2. In der `oscam.conf` unter `[webif]` den CSS-Pfad einstellen, beispielsweise:

   ```ini
   httpcss = /etc/tuxbox/config/oscam/speedy_neon.css
   ```

3. Einstellung übernehmen und das WebIF mit **Strg + F5** neu laden.

Für Inferno X oder Phantom X den Dateinamen im CSS-Pfad entsprechend ersetzen.

Der Pfad ist ein Beispiel und muss zur eigenen Installation passen. Die bisherige CSS vorher sichern.

### Dein Design, deine Regeln

Die Einstellungen befinden sich am Anfang der CSS im Bereich `:root`:

Beispielwerte aus Neon 3D:

```css
--banner-hoehe: 180px;
--banner-sichtbarkeit: grid;
--log-schwarz: #000000;
--log-schrift: #00ff00;
--dvbapi-icon-breite: clamp(3.6rem, 2.7rem + 0.99vw, 4.40rem);
```

Mit `--banner-sichtbarkeit: none;` lässt sich der Banner ausblenden. Die Farben des eingebetteten Bannerbildes selbst sind fest. Die übrigen Designfarben sind anpassbar.

---

## 🇬🇧 English

**Your OSCam. Your colors. Your style.**

Transform your OSCam WebIF into a futuristic control center featuring a spectacular chrome banner, glowing neon accents and dark metallic surfaces. Everything is packed into a single CSS file — no OSCam source code modifications required.

### Three designs – three personalities

| Theme | Color palette | CSS file |
|---|---|---|
| ⚡ Neon 3D | Cyan, orange, chrome | [speedy_neon.css](speedy_neon.css) |
| 🔥 Inferno X | Lava red, fiery orange, dark metal | [speedy_inferno_x.css](speedy_inferno_x.css) |
| 💜 Phantom X | Neon violet, magenta, titanium chrome | [speedy_phantom_x.css](speedy_phantom_x.css) |

Each theme features its own embedded banner and color palette. Only one CSS file is required at a time.

### Highlights

- Three futuristic themes with individual banners and lighting effects
- Modern 3D menus, buttons, tables and tooltips
- Centralized, customizable color palette
- Pure black live and status logs with independently adjustable text color
- Embedded DVBAPI protocol icon with adjustable size and preserved Enigma2 tooltip on supported HTML layouts
- Responsive design for HD, FHD, WQHD, 4K and mobile devices
- Banner and DVBAPI artwork embedded directly in the CSS

### Global layout update

All three themes include the extended layout fix: flexible button, table and form heights, corrected input and selection fields, vertical scrolling and a footer in the normal page flow. These changes are intended to keep Save and Reset buttons fully accessible even in smaller browser windows.

### Installation

1. Copy your chosen CSS file to your receiver or OSCam server.
2. Set the CSS path in the `[webif]` section of `oscam.conf`, for example:

   ```ini
   httpcss = /etc/tuxbox/config/oscam/speedy_neon.css
   ```

3. Apply the setting and refresh your browser with **Ctrl + F5**.

For Inferno X or Phantom X, replace the filename in the CSS path accordingly.

Adjust the example path to your installation and back up your existing stylesheet first.

### Make it yours

Edit the `:root` section at the top of the stylesheet to customize the palette, log colors, banner height and DVBAPI icon size. Set `--banner-sichtbarkeit: none;` to hide the banner. The embedded banner artwork has fixed colors.

Designed for modern browsers. Rendering may vary with the OSCam WebIF version and browser.

---

**⚡ BUILT TO GLOW. DESIGNED TO STAND OUT.**

Redesigned and enhanced by **speedy005**  
Original stylesheet by **Kitte888**.
