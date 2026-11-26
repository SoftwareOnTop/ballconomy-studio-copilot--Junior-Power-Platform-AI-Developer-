# Ballconomy Studio Copilot

**Copilot Studio -agentti + Power Automate + Dataverse + Power Apps, viety Dev → Test managed-solutionina.**
*English summary at the bottom.*

Tekijä: Aaron Mäkinen · Rakennettu marraskuussa 2026 omassa Microsoft 365 -kokeiluympäristössä (0 €).

## Ongelma

Teen YouTube-kanavaa **Ballconomy** (countryball-kisoja ja maavertailuja oikealla datalla, noin 4 000 tilaajaa ja 5 miljoonaa katselua). Videot tuotetaan automaattisella animaatioputkella, joten vaikein kysymys on se, mitä tehdä seuraavaksi. YouTube Studio näyttää vain oman kanavan luvut. Halusin nähdä, miten Ballconomy pärjää 23 kilpailijaan verrattuna, ja saada dataan perustuvia ideoita seuraaviin videoihin.

## Ratkaisu

```
YouTube Data API ──(oma custom connector)──► Flow "Hae YouTube luvut" (joka aamu) ──► Dataverse: Kanavat, Historiat
YouTube RSS ──► Flow "Kilpailijahälytys" ──► Teams: "kilpailija julkaisi videon"         │
                                                                                          │
Käyttäjä ──► Copilot Studio -agentti ──► työkalu "Hae kanavavertailu" (agent flow) ◄──────┤
              ├─ ohjeet (rooli, säännöt, kiellot)   työkalu "Tallenna videoidea" ──► Dataverse: Videoideat
              └─ tietolähde: playbook-dokumentit                                          │
                                                                                          │
Power Apps (model-driven) ◄── näkymät, kaavio, kanavalomake, ideapankki ◄────────────────┘

Solution "Ballconomy Studio" (etuliite ballc, 26 objektia): Dev ──managed──► Test
```

| Kansio | Sisältö |
|---|---|
| [`solution/`](solution/) | Unmanaged-solution (lähdeversio), jonka voi tuoda omaan ympäristöön |
| [`docs/`](docs/) | Rakennusohje, testit, muutosloki, käsitteet |
| [`docs/kuvat/`](docs/kuvat/) | 114 kuvakaappausta jokaisesta vaiheesta (B–J) |
| [`connector/`](connector/) | YouTube Data API -connectorin OpenAPI-määrittely |
| [`data/`](data/) | Kanavalista (24 kanavaa) CSV:nä |

## Ilmoituksen vaatimukset ja missä ne näkyvät

| Vaatimus | Toteutus | Todiste |
|---|---|---|
| **Power Automate** | 4 flowta: ajastettu API-haku, kaksi agentin työkalua, RSS-tapahtuma → Teams | docs/RAKENNUSOHJE E–G, kuvat E*, F*, G* |
| **Copilot Studio** | Agentti: ohjeet, tietolähteet, 2 työkalua, hyväksyntä ennen tallennusta. Kehitetty versioina v1–v3. | docs/MUUTOSLOKI, kuvat F* |
| **Power Apps** | Model-driven app: kanavat, historia, ideapankki, kaavio "Tilaajat kanavittain" | kuvat H*, J39–J40 |
| **Dataverse** | 3 taulua + käyttöoikeusrooli *Ballconomy kayttaja* | kuvat C* |
| **Connectorit** | Oma custom connector (YouTube Data API v3) + Dataverse, RSS, Teams | kuvat B*, connector/ |
| **SharePoint** | Kokeiltu agentin tietolähteenä. Korvattiin ladatuilla tiedostoilla, koska haku vaati lisäkirjautumisen (ks. Opitut). | kuva F15, docs/MUUTOSLOKI |
| **Testaus ja dokumentointi** | 12 testin sarja, datan validointi ja ALM-testit | [docs/TESTIT.md](docs/TESTIT.md) |
| **Generatiivinen AI ja promptaus** | Ohjeissa rooli, säännöt, kiellot ja vastausmuoto. Työkalujen kuvaukset ohjaavat työkalun valintaa. Agentti ei keksi lukuja, eikä se paljasta ohjeitaan. | testit 5, 6, 10 (kuvat I*) |
| **API, käyttöoikeudet, tietosuoja** | Ks. "Tietoturva" alla | |
| **ALM ja Dev → Test** | Solution, connection referencet, environment variable, managed-vienti, **upgrade 1.0.0.2 → 1.0.0.3** | kuvat J*, TESTIT T-J1 ja T-J2 |
| **Suomi ja englanti** | Agentti vastaa käyttäjän kielellä | testi 4 (kuva I4) |
| **MCP (kandityö)** | Jatkokehitys: MCP-työkalu Copilot Studioon ja vertailu flow-työkaluun | tulossa |

## ALM: mitä tapahtui oikeasti

1. **Dev:** kaikki rakennettiin yhteen solutioniin (etuliite `ballc`). Flowt käyttävät connection referencejä, ja Teams-vastaanottajaa varten on environment variable.
2. **Export:** unmanaged 1.0.0.1 (lähde) ja managed 1.0.0.2 (julkaisu).
3. **Import Testiin:** 26 objektia tuotiin. Importissa kysyttiin kuusi yhteyttä ja ympäristömuuttuja. YouTube-connectorin API-avain *ei kulje* solutionissa, joten yhteys luotiin Testiin erikseen. Managed-objekteja ei voi muokata Testissä (kuva J12).
4. **Löydös Testissä:** Flow 1 kaatui yhteen 24 kanavasta. YouTube palautti `totalResults: 0`, koska CSV:ssä yhden kanavan ID:ssä oli pieni L ison i:n paikalla (`…W4lw` → `…W4Iw`). Devissä sama kanava toimi, koska se oli lisätty käsin oikealla ID:llä. Sama virhe oli RSS-osoitteessa, ja siksi Teams-hälytys ei toiminut.
5. **Korjaus devissä, versio 1.0.0.3:** flowhun ehto, joka ohittaa kanavan, jota ei löydy, joten yksi huono rivi ei enää kaada koko ajoa. Lisäksi RSS-ID korjattiin ja kanavalomakkeelle lisättiin kentät.
6. **Upgrade Testiin:** 1.0.0.2 → 1.0.0.3. Yhteydet säilyivät ("0 updates needed"), ja Flow 1, lomake ja kaikki 24 kanavaa toimivat ✅.

## Testitulokset

| Testi | Tulos |
|---|---|
| Agentti ja flowt (testit 1, 3–11) | ✅ 10/10 |
| Testi 2 (kasvu edellisestä päivästä) | odottaa kahden päivän dataa |
| Testi 12: managed-import Testiin | ✅ |
| Datan validointi: API vs. YouTube-kanavasivu | ✅ luvut täsmäävät |
| Upgrade 1.0.0.3 Testiin | ✅ |

Yksityiskohdat ja kuvaviitteet: [docs/TESTIT.md](docs/TESTIT.md).

## Tietoturva ja tietosuoja

- **API-avain** ei ole flowssa, solutionissa eikä tässä repossa. Se on vain connectorin yhteydessä, ja se on rajattu Googlessa pelkkään YouTube Data API v3:een.
- **Kirjautuminen:** agentti ja sovellus vaativat Microsoft Entra ID -kirjautumisen.
- **Käyttöoikeudet:** Dataversen rooli *Ballconomy kayttaja* antaa lukuoikeuden kanavien lukuihin ja oikeuden luoda ja muokata omia ideoita.
- **Hyväksyntä:** agentti kysyy ennen kuin tallentaa mitään Dataverseen.
- **Tietosuoja:** projektissa käsitellään vain julkista dataa (kanavien julkiset tilastot). Henkilötietoja tai yksityistä dataa (tulot, katseluaika) ei käytetä, ja agentti sanoo, ettei niitä ole saatavilla.
- **Ympäristökohtaiset asetukset:** connection referencet ja environment variable kytketään kohdeympäristössä. Tuotannossa yhteydet tehtäisiin palvelutilillä.

## Opitut

- **Data ei kulje solutionissa, vain rakenne.** Testiympäristön data (CSV) paljasti virheen, jota devissä ei näkynyt.
- **Validoi ulkoisen rajapinnan vastaus.** `200 OK` ei tarkoita, että data löytyi. Siksi flowssa on nyt `empty(items)`-ehto.
- **Korjaa devissä, ei testissä.** Testissä yhden flown päälle syntyi vahingossa unmanaged-kerros (*Customized = Yes*). Oikea tapa on uusi versio ja upgrade.
- **SharePoint-tietolähde** vaati kokeiluympäristössä lisäkirjautumisen, joten playbookit ladattiin agenttiin tiedostoina. Agentti toimii samoin, mutta dokumenttien päivittäminen on käsityötä.

## Jatkokehitys

- Teams-vastaanottaja environment variablesta (nyt kovakoodattu).
- Yksittäisten videoiden luvut (connectorissa on jo ListPlaylistItems ja ListVideos).
- Vienti Testiin automaattisesti Power Platform Pipelinesilla tai GitHub Actionsilla.
- MCP-työkalu agenttiin ja vertailu flow-pohjaiseen työkaluun.

## Asennus omaan ympäristöön

1. Power Apps → Solutions → Import → `solution/BallconomyStudio_1_0_0_4.zip`.
2. Luo yhteydet (Dataverse, Teams, RSS) ja YouTube Data -yhteys omalla API-avaimella (Google Cloud → YouTube Data API v3).
3. Anna "Ilmoitusten vastaanottaja" -arvo.
4. Tuo `data/kanavat_import.csv` Kanava-tauluun ja aja *Hae YouTube luvut*.

---

## English summary

**Ballconomy Studio Copilot** is a Copilot Studio agent that tracks my YouTube channel Ballconomy (~4k subscribers, 5M views) and 23 competitors. A scheduled Power Automate flow calls the YouTube Data API through my own custom connector and stores the numbers in Dataverse. The agent answers questions like "how does Ballconomy compare to Ballionaires?" with an agent-flow tool, so numbers always come from data and are never generated by the model. It declines questions it has no data for, such as revenue or watch time. It suggests video ideas based on the data and a playbook, and saves them to Dataverse only after the user approves. A model-driven Power App shows the channels, a chart and the idea backlog, and an RSS-triggered flow posts a Teams alert when a competitor publishes.

Everything is in one solution with connection references and an environment variable. It was exported as managed and imported into a separate Test environment. Testing there found a data bug: one channel ID had a lowercase *l* instead of a capital *I*. I fixed it in Dev, added a guard condition to the flow, released 1.0.0.3 and **upgraded** Test without editing it by hand. The full test log, changelog and 114 screenshots are in `docs/`.
