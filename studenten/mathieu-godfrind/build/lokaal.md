# Build lokaal: vergelijking cloud tegen lokaal

## Mijn verwachting (vooraf)

Ik verwacht dat het lokale model even goed scoort als in de cloud (9 op 10 op T01-T10). Waarom: de taak is simpel, het model moet gewoon mijn regels A-D volgen en citeren.

## Model en laptop

- Model: `gemma4:e2b-it-q4_K_M` (via Ollama)
- Geheugen van deze laptop: 16 GB
- Prompt: v3, de laatst gemeten versie (bol.com)
- Laatste cloud-score uit build/log.md (v3, claude -p met Haiku 5.5, 15 oktober 2026): T01-T10: 9 op 10 per run. T05 was in beide runs fout.

## Zo start je de run

Zet eerst Ollama aan. Open dan PowerShell in je eigen map (`studenten\mathieu-godfrind`), zet je wifi uit en typ:

```
.\build\lokaal-run.ps1
```

Het resultaat komt onder "Resultaten" in dit bestand.
