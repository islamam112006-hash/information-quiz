# QuizMaster

A quiz game that pulls questions from the Open Trivia Database and plays them one at a time against a countdown timer.

**Live demo:** https://islamam112006-hash.github.io/information-quiz/

## Features

- Start screen with a player name, category, difficulty and number of questions
- Questions and multiple-choice answers fetched from the Open Trivia DB API, with HTML entities decoded and answers shuffled
- A countdown timer per question that warns near the end and moves on when it runs out
- Progress through the quiz, then a results screen with the score and percentage
- A high-score board of the best runs, saved in `localStorage` and sorted by score
- Loading and error states when the API call fails

## Tech

- HTML, CSS and vanilla JavaScript, split into `quiz.js`, `question.js`, `ui-controls.js` and `index.js` as ES modules
- Open Trivia Database API
- Font Awesome icons

## Run it

The scripts are ES modules, so serve the folder with any static server (or just open the live demo). Opening `index.html` straight from disk will not load them.
