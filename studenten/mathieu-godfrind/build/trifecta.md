# Oefening 1: de trifecta van mijn eigen AI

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

## Tel samen

Alle drie in 1 gesprek: Gmail alleen heeft al de 3 benen. Ook WebSearch + Bash samen.

## Het been dat ik wegknip

Ik zet send_message, reply en forward op Always ask in de Gmail-connector. Been 3 is dus niet weg: Claude kan nog mailen, maar moet het mij altijd eerst vragen. Ik ben de rem. Echt wegknippen kan met Never allow. Wat ik verlies: ongeveer 10 seconden per mail.
