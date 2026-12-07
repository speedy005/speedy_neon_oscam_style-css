# ⚡ Speedy Neon WebIF 3D

**CYBERPUNK EDITION — OSCAM CONTROL CENTER**

![Speedy Neon WebIF 3D – design preview](speedy-neon-preview.png)

*Design preview with illustrative status and log data / Designvorschau mit beispielhaften Status- und Logdaten.*

[🇩🇪 Deutsch](#-deutsch) · [🇬🇧 English](#-english)

---

## 🇩🇪 Deutsch

**Dein OSCam. Deine Farben. Dein Style.**

Verwandle dein OSCam-WebIF in eine futuristische Kommandozentrale mit 3D-Chrom-Banner, leuchtenden Neon-Akzenten und dunklen Metallic-Oberflächen. Alles in einer einzigen CSS-Datei – ohne Änderungen am OSCam-Quellcode.

### Highlights

- Futuristischer Cyberpunk-Banner mit Cyan- und Orange-Leuchteffekten
- Moderne 3D-Menüs, Buttons, Tabellen und Tooltips
- Zentral einstellbare Designfarben mit deutschen Kommentaren
- Schwarze Live- und Status-Log-Fenster mit separat einstellbarer Schriftfarbe
- Integriertes DVBAPI-Protokoll-Icon mit einstellbarer Größe und erhaltenem Enigma2-Tooltip bei unterstützter HTML-Struktur
- Responsive Gestaltung für HD, FHD, WQHD, 4K und Mobilgeräte
- Banner und DVBAPI-Bild direkt in der CSS eingebettet

### Installation

1. `speedy_neon.css` auf den Receiver oder OSCam-Server kopieren.
2. In der `oscam.conf` unter `[webif]` den CSS-Pfad einstellen, beispielsweise:

   ```ini
   httpcss = /etc/tuxbox/config/oscam/speedy_neon.css
   ```

3. Einstellung übernehmen und das WebIF mit **Strg + F5** neu laden.

Der Pfad ist ein Beispiel und muss zur eigenen Installation passen. Die bisherige CSS vorher sichern.

### Dein Design, deine Regeln

Die Einstellungen befinden sich am Anfang der CSS im Bereich `:root`:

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

### Highlights

- Futuristic cyberpunk banner with cyan and orange lighting
- Modern 3D menus, buttons, tables and tooltips
- Centralized, customizable color palette
- Pure black live and status logs with independently adjustable text color
- Embedded DVBAPI protocol icon with adjustable size and preserved Enigma2 tooltip on supported HTML layouts
- Responsive design for HD, FHD, WQHD, 4K and mobile devices
- Banner and DVBAPI artwork embedded directly in the CSS

### Installation

1. Copy `speedy_neon.css` to your receiver or OSCam server.
2. Set the CSS path in the `[webif]` section of `oscam.conf`, for example:

   ```ini
   httpcss = /etc/tuxbox/config/oscam/speedy_neon.css
   ```

3. Apply the setting and refresh your browser with **Ctrl + F5**.

Adjust the example path to your installation and back up your existing stylesheet first.

### Make it yours

Edit the `:root` section at the top of the stylesheet to customize the palette, log colors, banner height and DVBAPI icon size. Set `--banner-sichtbarkeit: none;` to hide the banner. The embedded banner artwork has fixed colors.

Designed for modern browsers. Rendering may vary with the OSCam WebIF version and browser.

---

**⚡ BUILT TO GLOW. DESIGNED TO STAND OUT.**

Redesigned and enhanced by **speedy005**  
Original stylesheet by **Kitte888**.
