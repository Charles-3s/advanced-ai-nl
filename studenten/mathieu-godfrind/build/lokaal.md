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

| ID | Verwacht antwoord | Antwoord van het lokale model | Tijd (s) | goed? |
|---|---|---|---|---|
| T01 | GO | ``` / OORDEEL: NO-GO / RISICO'S: / - A: "OEM" — Het product doet zich voor als een merkproduct. / - D: "Logo/grafisch ontwerp" — document (deel 1, niet-pro \| deel 2, Pro): "Namaakartikelen." — Dit is een risico omdat het product een aangepast logo kan bevatten. / UITLEG: Het product wordt aangeboden met een OEM-merknaam en het impliceert een namaakrisico. / ``` | 284.9 | |
