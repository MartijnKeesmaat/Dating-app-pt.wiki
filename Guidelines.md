## Repository

Chosen repository: [Dating App - @Kalemis](https://github.com/kalemis/assignments)

_We used this repo because it has the most solid foundation. Other advantages were that it uses ejs as a templating engine and mostly follows the examples from the class. This allows everybody to understand the project more easily than other repo's._

Development in: [Dating app (Forked) - @MartijnKeesmaat](https://github.com/MartijnKeesmaat/Dating-app-pt)

_We forked the repository and made sure everyone had access to this repository._

## Communication

* Whatsapp _(for day to day contact)_
* Github Projects _(kanban board)_
* A standard of 2 times a week of teamwork at the HvA.

## Code standard

[ES6](http://exploringjs.com/es6/ch_core-features.html)

_We decided we wanted to use ES6 because we believe that we will need to use this more often in the future. Most importantly, during our internship many will be using ES6. So it would be a great learning opportunity and preparation. We also did a little bit of research and the majority was really positive._ 

_Example: [this article about why you should use ES6](http://blog.thefirehoseproject.com/posts/12-reasons-es6-future-javascript-web-development/)_

## Linters

See: [.eslintrc.js](https://github.com/MartijnKeesmaat/Dating-app-pt/blob/master/.eslintrc.js)

_We decided to use this ES lint as a linter for our code. We decided to use the google standard, which was already in the repository from Artemis. The setup used was created by Google, but she already found that is was a bit too strict in some cases. So we adjusted the setup just a little bit and it worked perfectly after that._

## Commit message guidelines

* Use of 'Change', 'Fix', 'Add', 'Delete'
* Keep it simple
* Never end with a dot (.)
* Max. 10 words in a title

Source: [Dylan C. Kendal - _Writing good commit messages_](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

_We looked at a few common commit message guidelines and chose the one created by Dylan C. Kendal. We really liked this one because it focusses on keeping your messages clean and simple. This one was a really good option because it is so simple since not all of our team members are that used to using git._

## Branching workflow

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

_The first thing we did was protecting our master branch. We wanted to prevent to ever commit to master since that is where the real problems can arise. After that, we created a develop branch which would be our test branch. In this branch, we test everything before we merge it with master. This branch is used for a final test of the features together. But each separate feature has its own branch too. In this branch, we create the feature and test it, make changes after a code review and then merge it with develop again where we can test it with all the other features too. We really wanted to work in this way since not everyone is used to using git and otherwise a lot of problems could arise. Even if we all were really experienced in git, we would still probably use this way of working since it is really save._

## Deployment

Deployment at the end of each week.

_For deployment we used Heroku. This was already in the repository we started to work with from Artemis. She chose Heroku, even though her initial choice was Now but that didn't work very well. So with a little bit more setup, it worked really well with Heroku. We actually didn't deploy from the same machine, so we also did a setup on Martijn's computer and that worked really well too. We managed to get continuous deployment working._

## Pull-request

When a feature is ready a _pull request_ should be created to the **develop** branch with a minimum of 1 code review.

_We wanted a minimum of one code review per pull request since we should at least once check if the code didn't break anything and to check for small mistakes which you could easily overlook (for instance console.log). Sometimes we even did more code reviews, depending on how busy we were with our own features. But for every pull request, at least one review was requested and done._

## CSS Preprocessor
An important feature of CSS-preprocessors is the ability to distribute the styling code into multiple files. This feature is crucial to our project because we'll be working together with at least 2 or more people on our styling at a time. It will also help with keeping our styling clean and orderly. To stay consistent with our branding we used a set of variables. This feature is also available in newer versions of CSS, but since we want to [support IE](https://caniuse.com/#search=css%20variables), we cannot use the standard implementation of CSS variables.

At the moment we are using SASS. But before we tried out PostCSS.

[See here why we changed to SASS](https://github.com/MartijnKeesmaat/dating-app/wiki/4.6_PostCSS-vs-SASS)