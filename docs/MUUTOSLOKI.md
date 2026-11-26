# Agentin muutosloki

Kirjaa jokainen versio heti kun teet sen. Tämä on näyttö siitä, että olet rakentanut ja jatkokehittänyt agenttia.

| Versio | Päivä | Mitä muutin | Miksi | Testitulos |
|---|---|---|---|---|
| v1 | | Ohjeet + playbook-dokumentit tietolähteeksi | Agentti osaa kertoa kanavasta ja tuotantoputkesta | testit 7 ja 10: |
| v2 | | Työkalu "Hae kanavavertailu" (Flow 2) | v1 ei osannut vastata lukukysymyksiin tai arvasi | testit 1–6: |
| v3 | | Työkalu "Tallenna videoidea" (Flow 3) + kysy ennen tallennusta | Ideat talteen, ihminen hyväksyy | testit 8–9: |
| v4 | | (korjaus testien perusteella) | | __/12 → __/12 |
| v5 | | Dataverse MCP -palvelin työkaluksi (bonus) | Historiakysymykset; vertailu flow-työkalun ja MCP:n välillä | |

## 26.11.2026 – Flow "Hae YouTube luvut" valmis ja testattu
- Power Automate Premium -kokeilu (0 €, uusiminen pois) + lisenssi omalle käyttäjälle → flow aktivoitui.
- Testiajo 00:08: 24/24 kanavaa onnistui (List rows 200, Get channel statistics, Update a row, Add a new row).
- Esimerkki (Ballconomy): Tilaajat 3980, KatselutYht 6 197 855, Videoita 107, historiarivi "Ballconomy 2026-11-25".
- Huom: ensimmäisellä ajolla TilaajaMuutos = koko tilaajamäärä (vanha arvo tyhjä → 0). Seuraavasta päivästä alkaen todellinen päivämuutos.
- Kuvat: kuvat/E1–E12.

## 26.11.2026 – Lisenssit (kaikki 0 €)
- Power Automate Premium -kokeilu: 1/25 lisenssiä itselle, toistuva laskutus pois, vanhenee 24.12.2026.
- Microsoft Copilot Studio -kokeilu (viestikapasiteetti/krediitit): peruutus vahvistettu, käyttö jatkuu 25.12.2026 asti, ei veloitusta.
- Syy: Dataverse- ja custom connector -flow't vaativat Premium-lisenssin; agentti ja agent flow't kuluttavat Copilot-krediittejä.

## 26.11.2026 – Agentti v2: työkalu "Hae Kanavavertailu" liitetty
- Agent flow "Hae Kanavavertailu" julkaistu ja lisätty agentin Tools-kohtaan. Kuvaus AI:lle asetettu. Oikeus "Always allow", koska työkalu vain lukee.
- Testattu Previewssa: agentti vastaa oikeilla luvuilla ja päivitysajalla (T-F1).
- Kuvat F6–F8.

## 26.11.2026 – Agentti v3: tallennustyökalu + tietolähde vaihdettu
- Uusi agent flow "Tallenna videoidea" (syötteet Otsikko, Formaatti, Perustelu → Dataverse Videoideat → Respond "Idea tallennettu"). Oikeus **Ask for approval**, koska työkalu kirjoittaa dataa (human-in-the-loop). Kuvat F9–F14.
- SharePoint-tietolähde epäonnistui ("Knowledge search · unknown", vaatii lisäkirjautumisen/-lisenssin). Korvattu ladatuilla tiedostoilla 01_... ja 02_... .docx, SharePoint poistettu. Kuvat F15, F17.

## 26.11.2026 – Flow "Kilpailijahälytys" (G)
- Automated cloud flow: RSS "When a feed item is published" (Ballionaires, channel_id UCGBE4YgjhVhheyN8Qy-W4Iw) → Teams "Post message in a chat or channel" (Flow bot → Aaron). Viesti: teksti + Feed title + Primary feed link.
- Vastaanottaja toistaiseksi suoraan käyttäjä; environment variable "Ilmoitusten vastaanottaja" ei näkynyt klassisen editorin dynaamisessa sisällössä → vaihdetaan ALM-vaiheessa.
- Parannusidea v2: Condition Feed title does not contain "LIVE" (Ballionaires käynnistää liven muutaman tunnin välein).
- Kuvat G1–G2.

## 26.11.2026 – Model-driven app "Ballconomy studio" (H)
- Näkymä "Aktiiviset kanavat" (Kanava, lajittelu Tilaajat ↓), kaavio "Tilaajat kanavittain" (Bar, Sum(Tilaajat) × Nimi).
- Model-driven app: sivut Historiat, Kanavat, Videoideat. Agentin tallentamat 2 ideaa näkyvät sovelluksessa.
- Kasvu- ja historiakaaviot lisätään, kun Historia-dataa kertyy useammalta päivältä.
- Kuvat H1–H7.
- Sovellus julkaistu ja avattu Play-tilassa (H8). Incognito-ikkunassa näkyy 'Sign In' -banneri kolmannen osapuolen evästeiden takia; ei vaikuta dataan.

## 26.11.2026 – J: ALM-valmistelu
- Test-ympäristö "Ballconomy Test" luotu (Trial, 30 pv, Dataverse; Developer-tyyppiä ei voinut luoda adminkeskuksesta).
- Havainto: Copilot Studio -agentti ei ollut solutionissa (Agents 0). Lisätty Add existing → Agent, jolloin mukaan tulivat agentin komponentit ja workflowt. Solutionissa nyt 26 objektia: Agents 1, Agent components 6, Apps 1, Cloud flows 4, Connection references 7, Custom connector 1, Environment variable 1, Security role 1, Site map 1, Tables 3. (Kuvat J1–J2)

## J: ALM, managed-import Testiin (27.11.2026 klo 00.21)
- Export unmanaged 1.0.0.1 ja managed 1.0.0.2. Managed importattu Ballconomy Test -ympäristöön (trial-eu-11ad709f).
- YouTube custom connectorin yhteys (API-avain) luotiin Testiin käsin ja kytkettiin yhteysviitteeseen Default Solutionin kautta, koska managed-solutionissa viitettä ei voi muokata.
- Kaikki 4 flowta On. Kanavat CSV:llä Testiin.
- Löydös: Ballionairesin ID `…W4lw` → oikea `…W4Iw` (iso i). Korjattu CSV:hen, Testin dataan ja dokumentteihin. Flow 1 Testissä ✅ 24/24.
- Seuraava versio 1.0.0.3 (devissä): ehto "items tyhjä → ohita kanava", Kilpailijahälytyksen RSS-ID korjaus, YouTubeID/Taso/Tilaajat Kanava-lomakkeelle, Hae Kanavavertailun ylimääräisen unmanaged-kerroksen poisto Testistä.

## v1.0.0.3 (27.11.2026 klo 00.48)
- Hae YouTube luvut: Condition `empty(body('Get_channel_statistics')?['items']) = false`. Jos kanavaa ei löydy, se ohitetaan eikä koko ajo kaadu.
- Kilpailijahälytys: RSS-osoitteen ID korjattu (`…W4Iw`).
- Kanava-pääform: lisätty YouTubeID, Videoita, KatseluYht, Tilaajat, Taso, TilaajaMuutos ja Päivitetty.
- Export managed 1.0.0.3 → Upgrade-import Testiin ✅
