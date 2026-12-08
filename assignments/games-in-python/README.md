# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a complete Hangman word-guessing game using Python strings, loops, conditionals, and user input. Practice representing a hidden word and tracking the player's progress.

## 📝 Tasks

### 🛠️ Set Up the Word and Game State

#### Description
Create the initial game state by selecting a word and preparing the display that hides its letters.

#### Requirements
Completed program should:

- Store a predefined list of words.
- Randomly select one word from the list.
- Track the number of incorrect guesses remaining.
- Display an underscore for each unguessed letter, such as `_ _ _ _`.
- Keep track of letters already guessed.

### 🛠️ Process Player Guesses

#### Description
Create a loop that accepts letter guesses and updates the game state after each guess.

#### Requirements
Completed program should:

- Prompt the player to enter one letter.
- Accept guesses regardless of letter case.
- Inform the player when a guess has already been made.
- Reveal every matching letter in the hidden word.
- Reduce the remaining attempts only for incorrect guesses.
- Show the player's progress after every valid guess.

### 🛠️ Finish the Game

#### Description
Add win and loss conditions, then display the appropriate result to the player.

#### Requirements
Completed program should:

- End the game when every letter in the word is revealed.
- Display a win message and the completed word.
- End the game when no incorrect guesses remain.
- Display a loss message and reveal the hidden word.
