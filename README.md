# 🇳🇱 NL SHTF & Scanner Frequentielijst (CHIRP)

Een uitgebreide frequentielijst voor Nederland, geoptimaliseerd voor import in [CHIRP](https://chirp.danplanet.com/). Deze lijst is samengesteld voor communicatie in noodsituaties (SHTF), radioamateurs en luisteramateurs (scanners).

De lijst bevat o.a. PMR, LPD, Marifoon, Luchtvaart (Schiphol), Repeaters en Nooddiensten, netjes gegroepeerd op kanaalnummer.

## 📋 Inhoudsopgave (Kanaalindeling)

De kanalen zijn logisch ingedeeld in blokken om navigatie op de portofoon makkelijker te maken:

| Kanaal (Loc) | Groep | Beschrijving | Modulatie |
| :--- | :--- | :--- | :--- |
| **1 - 16** | **PMR446** | Vergunningsvrije portofoonkanalen (Analoog) | NFM |
| **17 - 85** | **LPD** | Low Power Device (Vergunningsvrij) | FM |
| **101 - 117** | **OV** | Combofoon (Arriva, Connexxion, busdiensten) | NFM |
| **118 - 134** | **Luchtvaart** | Sportvliegerij, Ballonvaart, Zweefvliegen | **AM** |
| **135 - 136** | **GVB** | GVB Haven | NFM |
| **137 - 139** | **Luchtvaart** | Amsterdam Information (FIS) | **AM** |
| **201 - 269** | **Repeaters** | Radioamateur Repeaters (2m & 70cm) | FM |
| **301 - 400** | **Schiphol** | Toren, Radar, Grondpersoneel, Beveiliging | **AM** / NFM |
| **401 - 459** | **Marifoon** | Scheepvaart, Bruggen, Sluizen, Havendienst | NFM |
| **460 - 470** | **Reddingsbrigade** | KNBRD landelijke kanalen | NFM |
| **501 - 513** | **Nood / SAR** | Rode Kruis, KNRM, SAR, Noodkanalen | NFM / AM |
| **514 - 532** | **DARES** | Noodcommunicatie door zendamateurs | NFM |
| **533 - 535** | **Militair** | Air-to-Air, NATO Tower | **AM** |
| **536 - 542** | **DARES** | Aanvullende regionale en lokale kanalen | NFM |
| **601 - 605** | **Ruimtevaart** | ISS (International Space Station), Satellieten | FM |
| **701 - 714** | **Events** | Landelijk Evenementen | NFM |

## 🚀 Hoe te gebruiken

1. Download een van de twee bestanden uit deze repository of van de [releasepagina](https://github.com/dekiller82/SHTF-Chirp-NL/releases):
   * `shtf_chrip_nl_tx_disabled.csv`: zenden staat uit op **alle** kanalen, ook PMR446 en LPD (alleen luisteren).
   * `shtf_chrip_nl_tx_enabled.csv`: zenden is mogelijk op alle kanalen. Lees eerst de waarschuwingen hieronder.
2. Open **CHIRP**
3. Ga naar `File` -> `Open`.
4. Selecteer het `.csv` bestand.

## ⚠️ Belangrijke Waarschuwingen

### 1. Juridisch (Zenden)
* **PMR446 & LPD (1-85):** Dit zijn de enige kanalen waarop je **vergunningsvrij** mag zenden. Let op: officieel moet je hiervoor goedgekeurde (niet-programmeerbare) portofoons gebruiken met een vastgezette antenne.
* **OV & Schiphol Bedrijven (101-117, 135-136 & 373-400):** Alleen luisteren. Zenden verstoort bedrijfskritische processen en is strafbaar.
* **Luchtvaart & Schiphol Air (118-134, 137-139 & 301-372):** Zenden is **streng verboden**. Dit zijn AM-frequenties. Het verstoren van luchtvaartcommunicatie is een ernstig misdrijf.
* **Amateur Repeaters (201-269):** Alleen zenden indien je in het bezit bent van een geldige zendamateur-licentie (N of F registratie).
* **Marifoon (401-459):** Alleen zenden met een Marifooncertificaat (Basiscertificaat, Marcom-B/A) en een geregistreerd schip. Zenden vanaf het land is niet toegestaan.
* **Reddingsbrigade (460-470):** Alleen voor geautoriseerde hulpverleners tijdens inzet.
* **DARES (514-532 & 536-542):** Alleen zenden met een zendamateur-registratie.
* **Militair (533-535):** Alleen luisteren.
* **Nooddiensten & SAR (501-513):** Dit zijn de meest kritieke kanalen. Zenden is **alleen toegestaan in levensbedreigende situaties** wanneer alle andere communicatiemiddelen falen. Onterecht gebruik van deze kanalen wordt zeer zwaar beboet.
* **Ruimtevaart (601-605):** Zenden naar satellieten vereist een zendamateur-licentie.
* **Events (701-714):** Alleen zenden met toestemming of vergunning van de gebruiker.
* **Alleen luisteren is altijd toegestaan**

De TX disabled-versie blokkeert zenden alleen op de geheugenkanalen (`Duplex = off`), niet in de VFO-modus. Controleer na het importeren in CHIRP of `Duplex` op `off` staat; niet elke radio ondersteunt dit.

### 2. Technisch (AM vs FM)
Een groot deel van deze lijst (Luchtvaart / Schiphol / 118-136 MHz) gebruikt **AM-modulatie**.
* Standaard Baofengs (UV-5R) ontvangen alleen **FM**. Je kunt de frequenties wel horen, maar het geluid zal vervormd zijn.

## 🛠 Compatibiliteit
Deze lijst is gestest op een Baofeng Uv-25 Plus

* De lijst gebruikt kanaalnummers tot 714. Radio's met 128 kanalen (zoals de UV-5R) kunnen niet de hele lijst bevatten; kopieer dan alleen de blokken die je nodig hebt.
* Kanalen 338, 339, 399, 400, 533 en 534 gebruiken AM buiten de gewone luchtvaartband. Veel portofoons ondersteunen dat niet; CHIRP slaat ze dan over bij het importeren.
* Kanalen 347, 348, 352, 353, 356, 359, 360, 364 en 365 liggen op 8,33 kHz-frequenties die CHIRP bij sommige radio's ook weigert.

## 🤝 Bijdragen
Fouten gevonden of is er een repeater frequentie gewijzigd? Maak gerust een Issue aan of stuur een Pull Request!

---
*Disclaimer: Gebruik van deze frequentielijst is op eigen risico. De auteur is niet verantwoordelijk voor onjuist gebruik van zendapparatuur.*
