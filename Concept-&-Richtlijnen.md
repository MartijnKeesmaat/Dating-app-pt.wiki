# Concept & Guidelines

* [Concept](#concept)
* [Guidelines](#richtlijn)

## <a name="concept"></a>Concept

&#8212; DATING APP &#8212;

* Matching through films and series
* Find a date in the airplane / train / bus / tram
* Matching through photo's of subjects
* **Match people (who create music) through music** &#60;
* Match through a poem or short story

**Requirement list:**

* Filter feature &#10004;
* Inlog feature &#10004;
* Register feature &#10004;
* Ice-breaker &#10004;
* <del>Spotify / Soundcloud music (mini) player &#10004;</del> 
* <del>Friend request</del>
* Extra feature: favorites
* Event





## <a name="richtlijn"></a>Guidelines

**Repository**

Chosen repository: [Dating App - @Kalemis](https://github.com/kalemis/assignments)
We used this repo because it has the most solid foundation. Other advantages were that it uses ejs as a templating engine and mostly follows the examples from the class. This allows everybody to understand the project more easily than other repo's.

Development in: [Dating app (Forked) - @MartijnKeesmaat](https://github.com/MartijnKeesmaat/Dating-app-pt)
We forked the repository and made sure everyone had access to this repository.

**Doelgroep**

Music-lovers from 16 - 45 years old.

**Communication**

* Whatsapp (for day to day contact)
* Github Projects (kanban board)
* A standard of 2 times a week of teamwork at the HvA.

**Code standard**

[ES6](http://exploringjs.com/es6/ch_core-features.html)

**Linters**

See: [.eslintrc.js](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/master/.eslintrc.js)

**Commit message guidelines**

* Use of 'Change', 'Fix', 'Add', 'Delete'
* Keep it simple
* Never end with a dot (.)
* Max. 10 words in a title

Source: [Dylan C. Kendal - _Writing good commit messages_](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

**Branching workflow**

* Master (branch)
  
  Master protection (Pull request & code review (minimum of 1)).

  * Develop (branch)

    For testing purposes of the app.

     * Features (branch)
       
       With all the features

         * Filter  (feature 1)
         * Profiel (feature 2)
         * Login   (feature 3)
         * etc.

**Deployment**

Deployment at the end of each week.

**Pull request**

When a feature is ready a _pull request_ should be created to the **develop** branch with a minimum of 1 code review.