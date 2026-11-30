# Live peiling voor de digiworkshops (prototype)

Deelnemers scannen een QR-code en stemmen op hun smartphone: geen app, geen account, geen login.
De resultaten verschijnen live en geanimeerd op de poll-slide zelf.

Alles is gratis:
- **GitHub Pages** host de stempagina (statische bestanden).
- **ntfy.sh** is de gratis, open-source "doorgeefluik"-dienst. Telefoons sturen er hun stem naartoe en de presentatie leest mee.

Er draait geen eigen server en er is geen database.

## Bestanden

| Bestand | Wat |
|---|---|
| `vote.html` | De stempagina voor de smartphone: grote knoppen, hoog contrast, "Bedankt!". |
| `index.html` | Stuurt het korte webadres (…github.io/stem) door naar `vote.html`. |
| `presenter-demo.html` | Een voorbeeld-poll-slide met de vraag, de QR-code, het korte webadres en een live staafdiagram. |
| `qrcode.js` | QR-bibliotheek (qrcode-generator 2.0.4, MIT-licentie, © Kazuhiko Arase). De QR-code wordt lokaal gemaakt, zonder externe dienst. |

## Eenmalig instellen (±20 minuten)

1. **Maak een GitHub-account aan**, als je er nog geen hebt. Ga naar https://github.com en registreer gratis.
2. **Maak een nieuwe repository** met de naam `stem`. Klik op **New repository**, kies **Public** en vink "Add a README" aan.
3. **Upload de bestanden.** Klik in de repository op **Add file → Upload files** en sleep `vote.html`, `index.html`, `qrcode.js` en eventueel `presenter-demo.html` erin. Klik daarna op **Commit changes**.
4. **Zet GitHub Pages aan.** Ga naar **Settings → Pages**. Kies onder "Build and deployment" de opties **Deploy from a branch**, **main** en **/(root)**, en klik op **Save**.
   Na 1 à 2 minuten staat de site op `https://GEBRUIKERSNAAM.github.io/stem/`.
5. **Kies een eigen "kamercode".** Dat is een moeilijk te raden naam, bv. `lede-k7q2m9x4p1`: letters, cijfers en `-`, 12 tot 60 tekens.
   De code werkt als een wachtwoord voor jouw kanaal op ntfy.sh. Iedereen die de code kent, kan meelezen of stemmen sturen.
   Vul ze op **twee** plaatsen in:
   - in `vote.html` bij `DEFAULT_KAMER` (pas het aan via het potloodje op GitHub);
   - in je presentatie bij `"kamer"` in het blok `poll-config`.
6. **Vul in het `poll-config`-blok van de presentatie je webadres in:**
   ```json
   {
     "relay": "https://ntfy.sh",
     "kamer": "lede-k7q2m9x4p1",
     "stemUrl": "https://GEBRUIKERSNAAM.github.io/stem/vote.html",
     "korteUrl": "GEBRUIKERSNAAM.github.io/stem",
     "resultatenVerborgen": true
   }
   ```
7. **Test het.** Open `presenter-demo.html` op de Surface. Je kunt het bestand gewoon dubbelklikken, of het openen via GitHub Pages.
   Scan de QR-code met een gsm, één keer via wifi en één keer via mobiele data, en stem. Druk daarna op **R**.

## Vragen maken

Pas het blok `polls` in de presentatie aan. Er zijn twee manieren.

**A. JSON**
```json
[
  { "id": "gebruik", "type": "enkel", "vraag": "Hoe vaak gebruik je je smartphone?",
    "opties": ["Elke dag", "Soms", "Zelden"] },
  { "id": "apps", "type": "meer", "vraag": "Welke apps gebruik je?",
    "opties": ["WhatsApp", "itsme", "Bank-app"] },
  { "id": "gevoel", "type": "schaal", "vraag": "Hoe zeker voel je je?",
    "opties": ["😟", "🙁", "😐", "🙂", "😀"] },
  { "id": "phishing", "type": "quiz", "vraag": "Een sms van 'je bank' met een link. Wat doe je?",
    "opties": ["Klikken", "Zelf de bank bellen", "Kaartnummer sturen"], "juist": 1 }
]
```

**B. Het tekstformaat uit de intake** (zet dan `type="text/plain"` op het script-blok)
```
POLL: Wat is phishing?
TYPE: quiz
- Een soort vis
- Oplichting via mail of sms (juist)
```

Er zijn vier types:

| Type | Wat het doet |
|---|---|
| `enkel` | Eén antwoord. |
| `meer` | Meerdere antwoorden. |
| `schaal` | Emoji's of cijfers; toont ook een gemiddelde. |
| `quiz` | Eén antwoord; bij **R** wordt het juiste antwoord groen. Het juiste antwoord wordt nooit naar de telefoons gestuurd. |

Elke vraag heeft 2 tot 8 opties. Een **woordwolk** zit nog niet in dit prototype.

## Bediening tijdens de workshop

| Toets | Actie |
|---|---|
| → / PageDown / spatie | Volgende vraag. De vorige vraag sluit automatisch; de nieuwe opent en verschijnt vanzelf op alle gsm's. |
| ← / PageUp | Vorige vraag. Resultaten blijven bewaard. |
| **R** | Resultaten tonen of verbergen. Tot dan zie je alleen "x personen hebben gestemd". |
| **C** | Stemming sluiten. |
| **O** | Stemming (opnieuw) openen. |
| **N** | Deze vraag opnieuw beginnen, alle stemmen worden gewist. |
| **M** | Geen internet? Laat handen opsteken en tik de aantallen in, bv. `4,7,2`. |
| **D** | Demo-stem toevoegen. Alleen lokaal, om thuis te oefenen. |
| **B** | Zwart scherm. |
| **F** | Volledig scherm. |
| **H** | Hulpregel onderaan tonen of verbergen. |

Na een herlaadbeurt van de presentatie worden de stemmen van de laatste uren opnieuw ingelezen.

Deelnemers hoeven maar één keer te scannen. Laten ze de pagina open, dan verschijnt elke volgende vraag vanzelf.

## Inbouwen in je eigen HTML-deck

- **Simpelst:** neem `presenter-demo.html` als poll-deel van je deck. Kopieer de `<style>`, de `#slide`-HTML en het script naar je deck, of houd het als aparte pagina naast je deck.
- **Als iframe:** `<iframe src="presenter-demo.html" style="width:100%;height:100%;border:0">`. Let op: toetsen werken pas als je eerst in de iframe klikt. Je deck kan ook met `postMessage` toetsen doorgeven (niet uitgewerkt).

## Grenzen van de gratis ntfy.sh-dienst

ntfy.sh telt per IP-adres, en alle gsm's op de bibliotheekwifi hebben samen één IP-adres.

| Grens op ntfy.sh | Wat het betekent bij 20 deelnemers |
|---|---|
| 60 verzoeken in één keer, daarna 1 per 5 s | Iedereen scant en stemt bijna tegelijk: ±40 verzoeken. Dat past. |
| 250 berichten per dag per IP | 3 vragen × 20 stemmen + ±10 stuurberichten = ±70. Dat past, zelfs voor 2 sessies op één dag. |
| 30 open verbindingen per IP | Eén per gsm plus één voor de presentatie. **Tot ±28 gsm's op dezelfde wifi.** Komen er meer, laat dan een paar mensen mobiele data gebruiken. |
| Berichten blijven ±12 uur bewaard | Daarna zijn de stemmen weg. Noteer de resultaten als je ze wil bewaren. |

Krijgt een gsm toch "Het is even druk", dan volstaat het om 10 seconden te wachten en opnieuw te tikken.

## Privacy (tekst voor deelnemers of de bib)

"Je stemt anoniem. We vragen geen naam, e-mail of telefoonnummer. Je toestel krijgt een willekeurig nummer, zodat je maar één keer kunt stemmen. Stemmen gaan via de dienst ntfy.sh en worden daar na ongeveer 12 uur automatisch gewist."

ntfy.sh ziet wel het IP-adres en gebruikt het voor misbruikbeperking. Het hostingland van ntfy.sh staat niet in de privacyverklaring.

## Als ntfy.sh ooit niet volstaat

- **Eigen ntfy-server:** de software is open source. Zet `"relay"` in de presentatie en `RELAY` in `vote.html` op je eigen adres; verder verandert er niets.
- **Firebase Realtime Database (gratis Spark-plan, data in de EU mogelijk):** dat vergt een herschrijving van de twee kleine "relay"-stukjes code.

## Bekende beperkingen van dit prototype

- Het is niet live getest tegen ntfy.sh. De logica is getest met een gesimuleerde relay.
- De kamercode is geen echte beveiliging. Een deelnemer met technische kennis kan extra stemmen sturen. De presentatie controleert elke stem (juiste vraag, geldige keuze, één stem per toestel, max. 300 per vraag), maar kan een vals toestel-nummer niet herkennen.
- De klok van de laptop moet ongeveer juist staan, want na herladen worden stemmen voor gesloten vragen op tijdstip gefilterd.
