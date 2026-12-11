# Kilometerregistratie — GitHub Pages + Google Drive

Persoonlijke kilometerregistratie voor één gebruiker. GitHub Pages host de interface; Google Drive `appDataFolder` is bedoeld voor de cloudkopie.

## Wat deze eerste bouwversie bevat
- Woon-werkritten en zakelijke ritten (enkele reis of retour).
- Thuiswerkdagen, locaties en vergoedingsinstellingen.
- Jaar- en maandoverzicht.
- Afstandssnapshot en tariefsnapshot per rit.
- JSON-export en -import.
- Lokale browseropslag.
- Voorbereide Google Drive-koppeling via Google Identity Services en Drive API v3.

## Belangrijke status en beperkingen
De lokale registratiefunctionaliteit is opgenomen. De Drive-koppeling is voorbereid, maar moet na configuratie met jouw Google-account getest worden. Routenet is nog niet aangesloten. Er is nog geen conflictbeveiliging voor twee gelijktijdig geopende browsers; gebruik voorlopig één actieve sessie tegelijk. Maak regelmatig een JSON-back-up.

GitHub Pages is statische hosting. Er staan geen ritgegevens, tokens of API-sleutels in de repository. De Google OAuth-client-ID is een publieke identificatie; het tijdelijke toegangstoken blijft in het browsergeheugen. De Drive-scope `drive.appdata` beperkt de app tot zijn eigen verborgen appdatamap.

## 1. Publiceren via GitHub Pages
1. Maak een repository aan, bijvoorbeeld `kilometerregistratie`.
2. Upload `index.html`, `styles.css`, `app.js` en `README.md` naar de hoofdmap.
3. Ga naar **Settings → Pages**.
4. Kies **Deploy from a branch**, branch `main`, map `/ (root)`.
5. Open de URL die GitHub Pages toont.

## 2. Google Drive API en OAuth configureren
1. Open Google Cloud Console en maak een project aan.
2. Schakel **Google Drive API** in.
3. Configureer het OAuth-toestemmingsscherm. Als de app in testmodus staat, voeg jouw eigen Google-account toe als testgebruiker.
4. Maak een OAuth-client-ID van type **Web application**.
5. Voeg onder **Authorized JavaScript origins** de origin van je GitHub Pages-site toe, bijvoorbeeld `https://jouwgebruikersnaam.github.io` (zonder `/repositorynaam`).
6. Kopieer de client-ID.
7. Open de gepubliceerde app → Instellingen → plak de client-ID → **Client-ID opslaan**.
8. Herlaad de pagina en kies **Koppel Google Drive**. Log in met het Google-account waarin de gegevens moeten worden bewaard en verleen toestemming.

Bij de eerste koppeling wordt een JSON-bestand in de verborgen `appDataFolder` aangemaakt. Bij volgende koppelingen wordt het bestand opgehaald. Wijzigingen worden na een korte wachttijd gesynchroniseerd.

## 3. Beveiliging en gebruik
- Gebruik alleen je eigen Google-account.
- Zet nooit een Routenet API-sleutel, OAuth-token, wachtwoord of ritgegevens in GitHub.
- De client-ID is geen geheim, maar het access token wel; deel het nooit.
- Maak regelmatig een JSON-back-up via Instellingen.
- Bij intrekken van Google-toestemming moet je opnieuw koppelen.
- De huidige eerste Drive-koppeling gebruikt een tijdelijk access token. Bij verlopen sessie kan opnieuw koppelen nodig zijn.
- Gebruik voorlopig één actieve sessie tegelijk. Conflict-detectie en versieherstel moeten nog worden toegevoegd.
- Lokaal wissen verwijdert alleen de browserkopie, niet het Drive-bestand.

## 4. Nog te bouwen
- Routenet-routeberekening via een beveiligde server-side component. De API-sleutel blijft buiten browser en GitHub.
- Adreszoekfunctie en automatische snelste-routeberekening.
- Routenet-validatie op ten minste drie routes tegenover RAET-Visma.
- Conflict-detectie, versiebeheer en automatische back-ups.
- Afstandsmatrix en verdere rapportages.

## Werkgeversreferentie
Floralaan 214, Hardenberg → Steinfurtstraat 2, Zwolle: **39,77 km enkele reis** en **00:31:27**, volgens de opgegeven RAET-Visma referentie. Dit is geen Routenet-resultaat.
