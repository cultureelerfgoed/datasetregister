# Pilot datasetregister in de Triply-editor

Deze map bevat een back-up van de pilot waarin het RCE-datasetregister wordt beheerd in de Triply-editor. Datastewards voeren daar de beschrijvingen in, en de beheerder valideert ze.

Dit is de **werkomgeving** van de pilot. De gepubliceerde catalogus staat in de hoofdmap van deze repository (`datacatalog-rce-v1.*`). Die twee zijn niet hetzelfde.

## Bron

- Omgeving: `https://pilot.rce.triply.cc/rce/rce-catalog-ontwikkel` (Data-Catalog)
- Exportdatum: 17-12-2026
- Gemaakt door: Patrick Mout (team Thesauri & Linked data)

## Inhoud van `data/`

| Bestand | Graph | Quads | Inhoud |
|---|---|---|---|
| `data-model-2026-12-17.trig` | `.../graphs/data-model` | 1.768 | Het model: SHACL-shapes (formulieren en validatie), klassen en property groups |
| `data-editor-2026-12-17.trig` | `.../graphs/data-editor` | 17.126 | De data: 168 datasets en 232 distributies, plus kopieën van de RN2-begrippen |
| `default-2026-12-17.trig` | `.../graphs/default` | 698 | Bewerkingsgeschiedenis van de editor (snapshot van de catalogus) |

Alle drie de bestanden zijn gecontroleerd: ze zijn geldige TriG en zijn ongewijzigd overgenomen uit de export.

SHA-256-controlegetallen:

```
dbed0a5cc2ca9407849ea7577c87f1b8910f13852af7543455c503bfe6249199  data-model-2026-12-17.trig
e932a0a11ecd2f4afdfb12448749e942529ca285597b7fd11ce3a630d9584fbf  data-editor-2026-12-17.trig
8babcf4cae723fb9a54ec27eed3c3bab6f6a682fe7633d6d587ffd5973a32324  default-2026-12-17.trig
```

## Modelkeuzes in het kort

- Vocabulaire: DCAT (op weg naar DCAT-AP-NL 3.0), aangevuld met eigen eigenschappen in de namespace `dsr:` (`https://linkeddata.cultureelerfgoed.nl/def/datasetregister/`).
- Shapes staan in `dsrsh:` (`.../def/datasetregister/shape/`).
- Keuzelijsten verwijzen zoveel mogelijk naar RN2 (lijst *Dataset Concepten*, beheerd in PoolParty). De begrippen in `data-editor` zijn daar een alleen-lezen kopie van.
- Velden met `dsr:intern true` zijn interne beheergegevens. Die worden nooit gepubliceerd.

## Terugzetten

Wil je deze stand terugzetten in TriplyDB? Upload dan de drie bestanden naar een (nieuwe) dataset. De graph-namen staan in de bestanden zelf.

## Nieuwe back-up

1. Exporteer in TriplyDB de drie graphs opnieuw.
2. Zet de bestanden in `data/` met de nieuwe datum in de naam.
3. Werk de tabel hierboven bij.
4. Commit via een pull request.
