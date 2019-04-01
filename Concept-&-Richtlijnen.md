# Concept & Richtlijnen

* [Concept](#concept)
* [Richtlijnen](#richtlijn)

## <a name="concept"></a>Concept

&#8212; DATING APP &#8212;

* Match op basis van films of series
* Date in het vliegtuig / trein / bus / tram
* Matching op foto's onderwerpen
* **Mensen (die muziek maken) matchen door muziek** &#60; -
* Match op basis van een gedicht of verhaal

**Dit hebben we:**

* Filter feature &#10004; _(Muziek genre)_
* Inlog feature &#10004;
* Matching met <del>foto's feature</del> <ins>muziek vragen</ins> &#10004;
* <del>Spotify / Soundcloud music (mini) player &#10004;</del> 
* Registreren
* <del>Friend request</del>
* Extra feature: verlanglijstje / favorietenlijstje
* Evenement





## <a name="richtlijn"></a>Richtlijnen

**Repository**

Gekozen repository: [Dating App - @Kalemis](https://github.com/kalemis/assignments)

Development in: [Dating app (Forked) - @MartijnKeesmaat](https://github.com/MartijnKeesmaat/Dating-app-pt)

**Doelgroep**

Jonge muziekliefhebbers van 16 tot 26 jaar.

**Communicatie**

* Whatsapp
* Github Projects

**Code standaard**

[ES6](http://exploringjs.com/es6/ch_core-features.html)

**Linters**

Bekijk [.eslintrc.js](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/master/.eslintrc.js)

**Commit message richtlijnen**

* Gebruik 'Change', 'Fix', 'Add', 'Delete'
* Wees kort en bondig
* Eindig niet met punt
* Max. 10 woorden in titel

Bron: [Dylan C. Kendal - _Writing good commit messages_](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

**Branching workflow**

* Master (branch)
  
  Master beschermen (Pull request & code review (minimaal 1)).

  * Develop (branch)

    Testversie van app.

     * Features (branch)
       
       Map met alle features.

         * Filter  (feature 1)
         * Profiel (feature 2)
         * Login   (feature 3)
         * etc.

**Deployment**

Deployment aan het eind van elke week.

**Pull request**

Als feature klaar is een _pull request_ naar **develop** branch met 1 persoon die de code reviewt.