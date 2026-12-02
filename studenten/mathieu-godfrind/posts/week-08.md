# Week 8: [jouw titel, in je eigen woorden]

## De trifecta van mijn AI

| Connector of tool | 1. Onbetrouwbare inhoud? | 2. Privédata? | 3. Weg naar buiten? |
|---|---|---|---|
| Gmail | ✔ iedereen kan me mailen | ✔ al mijn mails | ✔ send_message, reply, forward |
| CoinGecko | ✘ publieke prijzen | ✘ | ✘ |
| Claude Docs | ✘ | ✔ mijn documenten | ✔ export en delen |
| Artifacts | ✘ | ✘ | ✔ publish zet een pagina online |
| klantbericht (skill) | ✔ bericht van een vreemde koper | ✘ | ✘ ik verstuur zelf |
| Build: leveranciersproduct screenen | ✔ productpagina van een vreemde verkoper | ✘ | ✘ |
| WebSearch | ✔ webpagina's | ✘ | ✔ de zoekvraag gaat naar buiten |
| Bash | ✔ kan webpagina's ophalen | ✔ alle bestanden op mijn laptop | ✔ kan internet op |
| SendMessage, PushNotification, RemoteTrigger | ✘ | ✘ | ✔ |

Notities (schrijf ze uit in je eigen zinnen):
- Tel samen: Gmail alleen heeft al de drie benen. Ook WebSearch en Bash samen.
- Been dat ik wegknip: Gmail, send_message, reply en forward op Always ask. Dat is een rem, geen knip. Never allow knipt echt weg.
- Wat ik verlies: ongeveer 10 seconden per mail.

## De trifecta van mijn capstone-plek

Notities bij oefening 2 (Vinted-verkoop, de tool zoals ik hem echt gebruik: Build en klantbericht in een apart gesprek zonder Gmail, WebSearch en Bash):
- 1. Onbetrouwbare inhoud: productpagina's van AliExpress, Alibaba en DHgate, berichten van kopers, en mails van valse leveranciers of spammers.
- 2. Privédata: via Gmail al mijn mails, kopersnamen en -adressen, bestellingen. Via Bash alle bestanden op mijn laptop, ook verkoopcijfers en inkoopprijzen. Betaalgegevens staan niet in mijn mail of bestanden.
- 3. Weg naar buiten: Gmail (op Always ask), Bash en WebSearch naar internet, Artifacts naar een online pagina. Op Vinted zelf niets: berichten aan kopers verstuur ik zelf.
- Het been dat ik wegknip: been 3. Ik kopieer de pagina zelf en plak het antwoord zelf naar Vinted. Kost: ongeveer 1 minuut per product of bericht.
- Shadow AI: soms Perplexity voor een productvraag. Daar zitten mijn regels A-D niet in, en ik weet niet waar wat ik plak naartoe gaat.
- Zelfzeker fout: als de tool zelfzeker GO zegt bij een product met risico, koop ik het in. Ik controleer elk citaat met Ctrl+F. Een antwoord aan een koper lees ik altijd na.

## Mijn Build op mijn eigen laptop

Vergelijkingstabel: zie `build/lokaal.md`.

Notities:
- Installatie: ik las eerst het commando voor ik ja zei.
- Laptop: 16 GB geheugen. Model: gemma4:e2b-it-q4_K_M, gratis.
- Resultaat: T01 en T02 fout (NO-GO terwijl het GO is). Regel A over "voor Airpods Pro" niet gevolgd. Daarna crash bij T03 door te weinig geheugen, twee keer geprobeerd.
- Offline chat: het lokale model zei dat een gewone knuffel zeer onwaarschijnlijk CE nodig heeft. Mijn regel B zegt het tegendeel. Zelfzeker fout.
- Bij het nieuws zei het model eerlijk dat het het niet weet.
- Mijn conclusie: lokaal is voor mijn Vinted-verkoop niet bruikbaar op mijn laptop. Cloud blijft.
