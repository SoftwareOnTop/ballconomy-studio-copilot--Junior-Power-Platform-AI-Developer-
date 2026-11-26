# Termit selkokielellä (haastattelua varten)

Lue nämä ja kokeile selittää jokainen omin sanoin ääneen. Jos osaat selittää ne, osaat vastata ilmoituksen teknisiin kysymyksiin.

**API (rajapinta)** – Tapa, jolla ohjelma kysyy toiselta ohjelmalta tietoa. Tässä projektissa flow kysyy YouTubelta "montako tilaajaa kanavalla X on?" ja saa vastauksen JSON-muodossa.

**API-avain** – Salasana, jolla YouTube tunnistaa, kuka kysyy. Avain ei ole flow'ssa eikä missään tiedostossa, vaan connectorin yhteydessä. Lisäksi se on rajattu niin, että sillä voi käyttää vain YouTube-rajapintaa. Jos avain vuotaisi, sillä ei voisi tehdä muuta.

**Connector** – Power Platformin valmis "adapteri" johonkin palveluun (Excel, Outlook, Teams...). Kun valmista ei ole, tehdään **custom connector**, kuten tein YouTubelle. Siihen määritellään, mitä rajapinnalta voi kysyä ja mitä vastauksessa on.

**Flow (Power Automate)** – Automaatio, joka tekee vaiheet järjestyksessä. Se käynnistyy **triggeristä**: ajastuksesta (joka aamu klo 6), agentin kutsusta tai jonkin muutoksen jälkeen.

**Apply to each** – Silmukka: "tee nämä vaiheet jokaiselle riville".

**Copilot Studio -agentti** – Kielimalli, jolle annetaan:
- **ohjeet** (instructions): miten se käyttäytyy ja mitä se ei saa tehdä,
- **tietolähteet** (knowledge): dokumentit, joista se vastaa,
- **työkalut** (tools): flow't, joilla se hakee tai tallentaa tietoa.
Agentti päättää itse, mitä työkalua käyttää, työkalun **kuvauksen** perusteella.

**Promptaus** – Ohjeiden kirjoittamista kielimallille. Hyvissä ohjeissa kerrotaan rooli, mitä tehdään, mitä ei tehdä ja missä muodossa vastataan.

**Vastausten laadun arviointi** – Testikysymykset, joiden oikea vastaus tiedetään etukäteen. Ne ajetaan ennen ja jälkeen jokaisen muutoksen. Tärkeimpiä ovat kysymykset, joihin agentin *ei pidä* vastata, koska niistä näkee, keksiikö agentti asioita.

**Hallusinaatio** – Kielimalli keksii uskottavan näköisen mutta väärän vastauksen. Siksi luvut tulevat tässä projektissa aina Dataversesta työkalun kautta, eikä malli laske niitä itse.

**Human in the loop** – Ihminen hyväksyy ennen kuin agentti tekee muutoksen. Tässä projektissa agentti kysyy ennen idean tallennusta.

**Dataverse** – Power Platformin oma tietokanta. Siinä on taulut, käyttöoikeusroolit ja relaatiot, ja se kulkee solutionin mukana. *Tässä projektissa* data on kolmessa taulussa (Kanavat, Historiat, Videoideat). Valitsin Dataversen Excelin sijaan, koska siinä on käyttöoikeusroolit, se kestää monta samanaikaista käyttäjää ja taulujen rakenne kulkee solutionin mukana.

**SharePoint** – Microsoftin tiedostojen ja listojen palvelu. Sitä käytetään usein agentin tietolähteenä (ohjeet, dokumentit) ja pienenä tietovarastona (listat). *Tässä projektissa* playbook-dokumentit ovat SharePoint-sivustolla, ja agentti käyttää niitä tietolähteenä käyttäjän omilla oikeuksilla.

**Power Apps** – Sovellus, jolla käyttäjä katsoo ja muokkaa dataa. Canvas app on vapaasti suunniteltava sovellus, ja model-driven app rakentuu automaattisesti Dataversen taulujen päälle. *Tässä projektissa* tein model-driven appin, koska data on Dataversessa ja kaaviot syntyvät klikkaamalla.

**Käyttöoikeusrooli (security role)** – Määrää, mitä käyttäjä saa tehdä mihinkin tauluun: lukea, luoda tai muokata, ja koskeeko oikeus vain omia rivejä (User) vai kaikkia (Organization).

**Managed vs. unmanaged** – Unmanaged on kehitysversio, jota voi muokata. Managed on lukittu julkaisuversio, joka viedään testiin ja tuotantoon.

**Connection reference** – Solutionissa oleva "paikka" yhteydelle. Kun solution tuodaan uuteen ympäristöön, paikkaan kytketään sen ympäristön yhteys, esim. palvelutili.

**Solution** – Paketti, johon kaikki ratkaisun osat kootaan (flow't, agentti, connector, sovellus), jotta ne voi siirtää yhtenä kokonaisuutena ympäristöstä toiseen.

**ALM (sovelluksen elinkaarenhallinta)** – Miten ratkaisu viedään hallitusti kehityksestä tuotantoon:
1. Rakennetaan **Dev**-ympäristössä,
2. solution viedään ulos ja tallennetaan **versionhallintaan** (Git), jotta näkyy, mikä muuttui ja milloin,
3. testataan **Test**-ympäristössä,
4. viedään **Prod**-ympäristöön **managed**-muodossa, jolloin tuotannossa ei voi muokata mitään käsin.
Tämän voi automatisoida **CI/CD**-putkella (esim. GitHub Actions tai Azure DevOps).

**"Ilman riippuvuutta yksittäisen kehittäjän tunnuksista"** – Jos flow toimii minun omilla tunnuksillani ja minä lähden firmasta, flow lakkaa toimimasta. Siksi tuotannossa yhteydet tehdään **palvelutilillä** tai **service principalilla**, ja ne kytketään solutioniin **connection referencejen** kautta. Silloin samaa solutionia voi käyttää eri ympäristöissä eri tunnuksilla.

**Environment variable** – Asetus, joka on eri eri ympäristöissä (esim. testissä eri sähköpostiosoite kuin tuotannossa), jotta flow'ta ei tarvitse muuttaa.

**MCP (Model Context Protocol)** – Avoin standardi, jolla tekoälyagentti liitetään työkaluihin ja dataan. MCP-palvelin kertoo agentille, mitä työkaluja sillä on, ja agentti voi käyttää niitä. Se on vähän kuin USB-liitin tekoälylle: yksi tapa liittää monta eri järjestelmää. *Kandityössäni* liitin agentin pelimoottoriin MCP:llä. *Tässä projektissa* agentti käyttää Dataversea Microsoftin MCP-palvelimen kautta. Copilot Studion työkalut (flow't, connectorit) ovat samaa ajatusta: agentille annetaan työkalut ja kuvaukset, ja se valitsee, mitä käyttää.

## Flow'n lausekkeet (Hae YouTube luvut → Update a row)

YouTube palauttaa JSONin muodossa `{ "items": [ { "statistics": { "subscriberCount": "152000", ... } } ] }`.

- `body('Get_channel_statistics')` = koko vastaus
- `first(...?['items'])` = listan ensimmäinen (ainoa) kanava
- `?['statistics']?['subscriberCount']` = tilaajamäärä; `?` estää kaatumisen jos kenttä puuttuu
- `int(...)` / `float(...)` = YouTube antaa luvut tekstinä → muunnetaan Dataverse-sarakkeen tietotyyppiin
- TilaajaMuutos: `sub(uusi, vanha)`, `coalesce(vanha, 0)` ensimmäistä ajoa varten
- Paivitetty: `utcNow()` = ajon aikaleima

Haastattelulause: "Muunnan API:n JSON-vastauksen Dataverse-sarakkeiden tietotyyppeihin ja lasken muutoksen edelliseen ajoon."
