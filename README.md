# Familie Vakantieplanner

Website voor GitHub Pages, zonder andere diensten.

## Installatie
1. Maak op GitHub onder `ferdinandvandeg` een **public** repository `vakantieplanner` aan.
2. Upload **alle bestanden inclusief de map `.github/ISSUE_TEMPLATE/`**. Bij uploaden via GitHub kun je desgewenst de bestanden afzonderlijk aanmaken met hun pad.
3. Ga naar **Settings > General > Features** en zet **Issues** aan.
4. Ga naar **Settings > Pages** en kies **Deploy from a branch**, branch **main**, map **/(root)**, en sla op.
5. Website: https://ferdinandvandeg.github.io/vakantieplanner/

## Voorstellen door familie
Familieleden hebben een GitHub-account nodig en gebruiken de knoppen op de website. GitHub Issues-formulieren verzamelen hun voorstellen. Nieuwe voorstellen verschijnen **niet automatisch** op de website.

## Vakanties publiceren (beheerder)
Bewerk `vakanties.json` op GitHub en voeg goedgekeurde reizen toe. Voorbeeld:

```json
[
  {
    "naam": "Zomervakantie Italie",
    "bestemming": "Gardameer",
    "van": "2027-07-10",
    "tot": "2027-07-24",
    "status": "Gepland",
    "vervoer": "Auto",
    "accommodatie": "Camping (geen priveboekingsgegevens)",
    "programma": "Dag 1: aankomst\nDag 2: wandelen",
    "budget": "Nog te bepalen"
  }
]
```

Gebruik geldige JSON, met komma's tussen meerdere vakantie-objecten. Na commit verschijnt de wijziging op de website zodra GitHub Pages opnieuw gepubliceerd is.

## Rechten en privacy
- Geef familieleden **geen schrijfrechten** op de repository als je wilt dat alleen jij complete vakanties kunt verwijderen. Zij kunnen via Issues voorstellen indienen.
- GitHub Issues en de gepubliceerde site zijn openbaar bij een public repository. Gebruik geen gevoelige gegevens.
- Alleen de eigenaar of personen met de juiste GitHub-rechten kunnen `vakanties.json` wijzigen. Dit is een goedkeuringsproces, geen live gezamenlijke editor.
