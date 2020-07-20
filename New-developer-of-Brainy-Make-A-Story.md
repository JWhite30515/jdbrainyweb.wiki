Currently, the app has 6 stories that are available to the user:
* The Wacky Costume Party
* Santa Mixed-Up Helper
* Special Invention
* Friends Circus
* Magic Wheels
* Space Alien

The app carries out various functionalities: reading out the story, taking quizzes to select new words for the story, switching the word, pause/playing audio, going to other pages, and others.

As of now the web application still needs to have the data analytic platform (DAP) configured to it. In order to do so there needs to be several things done to the app currently:
* There would need to be a login page and the need to wrap each page component with authentication that redirects the user if they’re not authenticated.
* The connection of the database.
* Setting up production vs development endpoints for hosting the web app.
* Setting up authentication.

This DAP is for storing information for the user to access upon their login. Currently, the information that needs to be stored is:
* The users’ mastered words
 * * A word bank should be used to pull these completed words
 * * The word bank should show all the words the user completed
* The amount of time they’ve spent on the web app
 * *  This has not been implemented whatsoever
 * *  Should be able to see the users time spent on the app overall and each session

One of the things that also needs to be done is recording when the user has started a story and when they have completed it.
* When a user starts a story, the parts of the story are separated into various sections.
* Within these parts is where the correct text, audio, and image are pulled.
* A flag, boolean, can be placed in that first subsection to indicate that the story has been started once the users has selected a word
* The same can also be done for when a story has been completed, by adding a flag to the last subsection or afterward. At that point, all the images and words for the story will be added and the audio for text should be playing.

For the mastered words, an idea for completing this would be to access all the words that have their completed component set to TRUE. This can be found in the wordState.ts file, can be found by following src -> redux -> state -> wordState. An idea for creating the word bank is by iterating through word state like a list and checking each word for whether their completed value is true. If so, then they will be placed in the bank and shown to the user when they navigate to this page.
