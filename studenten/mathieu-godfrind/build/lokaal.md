# Build lokaal: vergelijking cloud tegen lokaal

## Mijn verwachting (vooraf)

Ik verwacht dat het lokale model even goed scoort als in de cloud (9 op 10 op T01-T10). Waarom: de taak is simpel, het model moet gewoon mijn regels A-D volgen en citeren.

## Model en laptop

- Model: `gemma4:e2b-it-q4_K_M` (via Ollama)
- Geheugen van deze laptop: 16 GB
- Prompt: v4, de laatst gemeten versie (Vinted, met het Vinted-document in de prompt)
- Laatste cloud-score uit build/test-vinted.md (v4, claude -p met Haiku 5.5, 25 november 2026, 1 run): T01-T10: 9 op 10. T05 fout (verkeerd label).

## Zo start je de run

Zet eerst Ollama aan. Open dan PowerShell in je eigen map (`studenten\mathieu-godfrind`), zet je wifi uit en typ:

```
.\build\lokaal-run.ps1
```

Het resultaat komt onder "Resultaten" in dit bestand.

## Resultaten (automatisch)

Voorstel, nog na te lezen door mij.

| ID | Verwacht antwoord | Antwoord van het lokale model | Tijd (s) | goed? |
|---|---|---|---|---|
| T01 | GO | OORDEEL: NO-GO RISICO'S: - A: "OEM" — Het product doet zich voor als een merkproduct. UITLEG: Het merknaam "OEM" kan duiden op een product dat is vervaardigd door een andere partij. - C: "enkele brutogewicht 0.3 kg" — Hoewel het gewicht bekend is, is er geen informatie over de breukbaarheid van de tas. UITLEG: Er is geen informatie over de breekbaarheid van de tas. | 162 | fout, F1. "OEM" staat op de pagina (regel 70). "0.3 kg" staat op de pagina (regel 150). Let op: het citaat "enkele brutogewicht 0.3 kg" staat over twee regels (149-150), niet letterlijk op één regel. |
| T02 | GO | OORDEEL: NO-GO RISICO'S: - A: "Airpods Pro hoesje" — Het product doet zich voor als een merkproduct. - D: "OEM/ODM-fabrikant" — document (deel 1, niet-pro \| deel 2, Pro): "Namaakartikelen." — Dit geeft aan dat het product door een OEM/ODM-fabrikant is gemaakt, wat een risico op namaak of replica inhoudt. UITLEG: Het product doet zich voor als een product voor een specifiek merk, en de fabrikant is een OEM/ODM-fabrikant. | 140.1 | fout, F1. "Airpods Pro hoesje" staat op de pagina (regel 175). "OEM/ODM" staat op de pagina (regel 225, als "OEM/ODM-fabrikant"). Het D-citaat "Namaakartikelen." staat in het document (build/bronnen/vinted-catalogusregels.md, regel 39). |

T03 tot T10: niet gedraaid, Ollama crashte bij T03 op mijn laptop (16 GB). Ik heb het 2 keer geprobeerd.
