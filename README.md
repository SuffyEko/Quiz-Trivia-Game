# Quiz / Trivia Game

A Python command-line quiz on programming fundamentals. Play successive rounds and track your best score across sessions using a local player profile.

## Run locally

From the project directory, run the game with Python 3. It uses the standard library and was verified with Python 3.12.

```bash
python3 main.py
```

## How to play

1. Enter `new` to create a player profile or `exist` to select an existing one. For a new profile, choose a username and a four-character demo password.
2. Enter `start` to begin. Type the letter for your chosen answer.
3. Each correct answer earns 10 points. An incorrect answer ends the round and displays your current and best scores.
4. Enter `yes` to play again or `no` to return to the profile prompt. At that prompt, enter `exit` to quit.

## Project structure

| File | Purpose |
| --- | --- |
| `main.py` | Runs the profile and quiz loops. |
| `core.py` | Selects questions, checks answers, calculates scores, and handles player profiles. |
| `ui.py` | Displays terminal prompts and scores. |
| `file_operations.py` | Loads and saves JSON data. |
| `trivia.json` | Stores the question bank. |
| `users.json` | Stores local player profiles, their most recent scores, and personal bests. |

Run the game from the project directory so it can find the JSON files. Profile passwords are stored as plain text in `users.json`, so use a throwaway value for this demo.
