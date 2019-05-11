# Login & Registreren

## Login

![Loginpage](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/develop/wiki/login.png)

Bij de login gebruiken we de data van de e-mail en het wachtwoord, omdat een e-mail uniek is en gelinkt is aan een persoon. De e-mail gebruiken we niet in de app zelf, alleen voor het inloggen en registreren. We gebruiken geen gebruikersnamen, omdat we in deze dating app de namen van de personen zelf willen laten zien om het persoonlijker te maken.

Het wachtwoord is gelinkt aan de persoon met de e-mail en kan alleen bij een match worden ingelogd.

## Registreren

![Registerpage](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/develop/wiki/register.png)

Het registreerformulier bevat veel datapunten. Dit hebben we gedaan om het profiel dat gemaakt wordt zo compleet mogelijk te maken, zodat de gebruiker zelf niet het profiel hoeft te bewerken en gelijk kan zoeken naar een potentiële date, en zodat andere gebruikers kunnen zien dat het een echt persoon is die de app gebruikt.

### Gegevens

![Registerform showing email, password and file-selection](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/develop/wiki/registerform-start.png)

#### E-mail

De e-mail wordt alleen gebruikt voor het inloggen en voor de validatie van de gebruiker. We gebruiken een e-mail omdat het unieke informatie is die door maar een persoon te gebruiken is.

#### Wachtwoord

Het wachtwoord heeft geen eisen waar het aan moet voldoen, maar moet bij het registreren en inloggen versleuteld worden verzonden. Eisen waar het wachtwoord aan zou moeten voldoen zijn:

1. het wachtwoord bevat minimaal 8 karakters;

2. het wachtwoord bevat minimaal een cijfer;

3. het wachtwoord becat minimaal een speciaal teken;

4. het wachtwoord bevat minimaal een hoofdletter.

We gebruiken een wachtwoord, omdat het uniek is aan de gebruiker met de email en omdat het profiel niet door een ander dan de gebruiker zelf kan worden gebruikt.

#### Foto uploaden

De gebruiker kan een profielfoto uploaden, zodat andere gebruikers kunnen zien hoe iemand eruit ziet. Er kan alleen een jpg, png of gif-bestand worden geüpload, zodat het niet een te groot bestand wordt om te verwerken en omdat deze formaten het meest worden gebruikt bij het opslaan van foto's.

We hebben ervoor gekozen om de gebruiker een bestand te laten uploaden, omdat de gebruiker direct na het registreren zijn profiel kan gebruiken met de foto die is geüpload en om er voor te zorgen dat er minder profielen komen zonder profielfoto's.

![Registerform showing textfield for first and lastname, age and location](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/develop/wiki/registerform-mid.png)

#### Naam

De gebruiker kan zijn voor- en achternaam invoeren, en dit wordt ook getoond op het profiel, zodat andere kunnen zien met wie ze kunnen daten. De voor- en achternaam wordt gebruikt voor het profiel zelf. We hebben voor een voor- en achternaam gekozen, omdat het aangeeft met wie de gebruikers praten en omdat het met de data van de email en het wachtwoord te matchen is.

#### Leeftijd

De gebruiker kan zijn leeftijd invoeren, die laat zien op het profiel hoe oud de persoon is. Er kan alleen als leeftijd 16 tot 45 jaar worden ingevoerd, omdat dit de doelgroep is waar we ons op richten. We gebruiken de leeftijd om gebruikers te laten filteren op leeftijd.

#### Locatie

De gebruiker kan zijn locatie invoeren, om te laten weten waar de gebruiker zich ongeveer bevindt. Hiermee kunnen andere gebruikers makkelijker een date vinden in de buurt.

![Registerform showing list of options for choosing music taste](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/develop/wiki/registerform-end.png)

#### Biografie

De gebruiker heeft de mogelijkheid om een biografie toe te voegen, zodat de gebruiker kan vertellen wat zijn persoonlijkheid is en wie hij zoekt als mogelijke date. We hebben deze optie toegevoegd, omdat het profiel hiermee compleet wordt en het voor de gebruiker sneller is om na het registreren een date te vinden.

#### Interesses

De laatste drie opties zijn keuzes die de gebruiker kan maken om te laten zien wat zijn muzieksmaak is en waar hij zich het meest bij associeert. De gebruiker kan zijn muziekgenre kiezen, zijn instrument en kiezen of hij een producer, zanger of eerder een van de bandleden is. Deze informatie gebruiken we om betere matches te maken en om gebruikers makkelijker met elkaar in gesprek te laten gaan.

## Vormgeving

De inlog- en registreerpagina hebben een blauw thema gekregen, geïnspireerd door onderzoek naar andere dating-apps. Dating-apps als [Badoo](https://badoo.com/) en [OkCupid](https://www.okcupid.com/) gebruiken voornamelijk een kleur en nemen dat als uitgangspunt voor het verdere ontwerp. Dit hebben we ook gedaan en we hebben met contrast gewerkt zodat het inlog- en registreerformulier eruit springt. Door ook het principe _one primary action per screen_ van [Joshua Porter](http://bokardo.com/principles-of-user-interface-design/) te gebruiken, hebben we het makkelijker gemaakt voor de gebruiker om te zien wat hij kan doen als hij op een van de pagina's terechtkomt.