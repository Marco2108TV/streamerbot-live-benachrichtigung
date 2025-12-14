# streamerbot-live-benachrichtigung

## Automatischer „Ich bin live“-Post auf Social Media

-> Videoanleitung auf YouTube:

Dieses Setup ermöglicht es, beim **Stream-Start automatisch Social-Media-Posts** zu erstellen – ohne direkt gegen Plattform-Regeln zu verstoßen.

---

## ✨ Features

- 🔴 Automatischer **„Ich bin live“-Post**
- 🎮 Spiel & Streamtitel werden automatisch übernommen
- 📱 Multi-Plattform-Posting
- 🧠 Plattform-konform (keine verbotenen APIs)
- 🖼️ Optional mit Bild (empfohlen für IG / TikTok)
- 🧾 Sauberer Fallback auf Text-Only möglich

---

## ⚠️ Wichtige Hinweise

- **TikTok Musik:**  
  Automatisierte Posts über APIs können **keine Musik enthalten**.  
  Das ist eine Einschränkung von TikTok selbst.

- **Bilder:**  
  Für Instagram & TikTok müssen Bilder über eine **stabile, öffentlich erreichbare URL** eingebunden werden  
  (z. B. GitHub Raw, eigener Webspace).  
  Discord-CDN-Links funktionieren **nicht zuverlässig**.

---

## 🔐 Sicherheit

- Der Webhook nutzt ein **Secret**, um unbefugte Requests zu verhindern
- Keine Tokens oder Zugangsdaten sind im Code enthalten

---

## 📌 Anpassungen

Im C# Code kannst du einfach ändern:

- Text & Emojis
- Hashtags
- Plattform-spezifische Bilder
- Fallback auf Text-Only
- Secret-Code
- Webhook-URL

Alles ist kommentiert.

---

## ❓ Häufige Fragen

**Warum kein direktes TikTok-Modul?**  
Die TikTok-Module in Make sind nur für **Ads & Reports**, nicht für Creator-Posts.

**Warum Buffer?**  
Buffer übernimmt die offizielle Plattform-Kommunikation und hält das Setup regelkonform.

---

## ❤️ Credits

Erstellt für die Streamer.bot Community.  
Feel free to fork, verbessern & teilen.

Viel Spaß & erfolgreichen Stream! 🚀
