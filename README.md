# 🚀 Artship — Deployment Guide
## Von 0 bis live auf bespokemoves.shop in ~15 Minuten

---

## Was ist in diesem Paket?

```
artship-deploy/
├── index.html                  ← Deine komplette Website
├── netlify.toml                ← Netlify Konfiguration
├── netlify/
│   └── functions/
│       └── claude.js           ← Sicherer KI-Proxy (API Key bleibt geheim)
└── README.md                   ← Diese Anleitung
```

---

## SCHRITT 1 — Anthropic API Key holen (5 Min)

1. Geh auf → **https://console.anthropic.com**
2. Account erstellen (Google Login möglich)
3. Links auf **"API Keys"** klicken
4. **"Create Key"** → Namen eingeben z.B. "artship"
5. Den Key **kopieren und sicher aufbewahren** — er sieht so aus:
   ```
   sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxx
   ```
   ⚠️ Du siehst ihn nur einmal! Sofort in Notizen speichern.
6. Guthaben aufladen unter **"Billing"** → min. $5 reicht für tausende Gespräche

---

## SCHRITT 2 — Netlify Account erstellen (2 Min)

1. Geh auf → **https://app.netlify.com/signup**
2. Mit Google einloggen (am einfachsten)
3. Fertig — du bist auf dem Dashboard

---

## SCHRITT 3 — Website deployen (2 Min)

1. Geh auf → **https://app.netlify.com/drop**
2. **Den ganzen `artship-deploy` Ordner** per Drag & Drop reinziehen
   (nicht einzelne Dateien — den ganzen Ordner!)
3. Netlify deployed automatisch
4. Du bekommst eine URL wie: `https://amazing-einstein-123.netlify.app`

---

## SCHRITT 4 — API Key sicher hinterlegen (2 Min)

⚠️ WICHTIG: Ohne diesen Schritt funktioniert die KI nicht!

1. In Netlify auf dein Projekt klicken
2. Oben auf **"Site configuration"**
3. Links auf **"Environment variables"**
4. **"Add a variable"** klicken
5. Key eingeben: `ANTHROPIC_API_KEY`
6. Value eingeben: `sk-ant-api03-dein-key-hier`
7. **"Save"** klicken
8. Dann oben auf **"Deploys"** → **"Trigger deploy"** → **"Deploy site"**

✅ Jetzt läuft die echte KI!

---

## SCHRITT 5 — Eigene Domain bespokemoves.shop (5 Min)

### In Netlify:
1. **"Domain management"** → **"Add a domain"**
2. `bespokemoves.shop` eingeben → **"Verify"** → **"Add domain"**
3. Netlify zeigt dir **Nameserver** an, z.B.:
   ```
   dns1.p01.nsone.net
   dns2.p01.nsone.net
   dns3.p01.nsone.net
   dns4.p01.nsone.net
   ```

### Bei deinem Domain-Anbieter:
Je nachdem wo du die Domain gekauft hast:

**GoDaddy:**
- Mein Konto → Domains → bespokemoves.shop → DNS verwalten
- Nameserver → "Benutzerdefiniert" → Netlify Nameserver eintragen

**Namecheap:**
- Domain List → Manage → Nameservers → Custom DNS → Netlify NS eintragen

**Google Domains / Squarespace:**
- DNS → Nameserver → Benutzerdefiniert → Netlify NS eintragen

⏱️ Die Domain ist meist nach 5–30 Minuten aktiv (manchmal bis 48h)

---

## SCHRITT 6 — HTTPS aktivieren (automatisch)

Netlify aktiviert SSL/HTTPS automatisch sobald die Domain verbunden ist.
Nichts zu tun! ✅

---

## ✅ Checkliste

- [ ] Anthropic API Key erstellt und Guthaben aufgeladen
- [ ] Netlify Account erstellt
- [ ] Ordner auf Netlify hochgeladen
- [ ] API Key als Umgebungsvariable hinterlegt
- [ ] Neu deployed nach API Key Eingabe
- [ ] Domain bespokemoves.shop verbunden
- [ ] Website testen: KI-Chat aufrufen und eine Frage stellen

---

## 🆘 Probleme?

**KI antwortet nicht:**
→ API Key prüfen (Schritt 4) → Neu deployen

**Domain zeigt falsche Seite:**
→ Nameserver beim Anbieter nochmal prüfen → Bis zu 48h warten

**Seite lädt nicht:**
→ In Netlify unter "Deploys" auf Fehler prüfen

---

## 💰 Kosten

| Service | Kosten |
|---------|--------|
| Netlify Hosting | **Kostenlos** (bis 100GB/Monat) |
| Anthropic Claude API | ~$0.003 pro Gespräch (sehr günstig) |
| Domain bespokemoves.shop | Bereits bezahlt ✅ |

**$5 Guthaben bei Anthropic = ca. 1.600 KI-Gespräche**

---

Viel Erfolg! 🎉
