# careflat-seite

Webseite für https://www.careflat.me (GitHub Pages). Keine Kundendaten in dieser Ablage – sie ist öffentlich.

- `index.html` – Startseite: Weg „Telefonisch“ (Calendly, lädt erst nach Klick) oder „Per E-Mail“ (Formular → Google-Formular im Hintergrund)
- `impressum.html`, `datenschutz.html`
- `assets/site.css` – gemeinsames Aussehen (Schrift Atkinson Hyperlegible Next lokal, keine Google Fonts, kein Tracking)
- Video-Links: `careflat.me/?v=R8` → Kürzel geht an Calendly (`utm_content`) und ans Formular
- `assets/careflat-vorschau.png` – Vorschaubild für WhatsApp/Facebook (1200 × 630). Quelle liegt lokal in `_privat/vorschaubild.html` (nicht im Repo); neu erzeugen mit Edge: `msedge --headless=new --hide-scrollbars --window-size=1200,630 --screenshot=assets/careflat-vorschau.png _privat/vorschaubild.html`
