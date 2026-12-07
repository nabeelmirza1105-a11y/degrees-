# Degrees of Separation

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Algorithm](https://img.shields.io/badge/Search-BFS-green)

A command-line program that finds the shortest connection between two actors through the movies they share. Built as part of CS50's Introduction to Artificial Intelligence with Python.

## Features
- Shortest-path search using breadth-first search (BFS)
- Handles actors who share the same name
- Works with small and large IMDb datasets

## Tech Stack
- Python 3.12 (standard library only)
- Git and GitHub

## Project Structure
```
degrees/
├── degrees.py          # Main program and search logic
├── util.py             # Node and frontier classes
├── small/              # Small dataset
├── large/              # Large dataset (not tracked by Git)
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation
```powershell
git clone https://github.com/nabeelmirza1105-a11y/degrees-.git
cd degrees
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## Usage
```powershell
python degrees.py small
```
For the large dataset, place its files in `large/` and run `python degrees.py large`.

## How It Works
Each actor is a state, and each shared movie is a link to another actor. BFS explores connections level by level, so the first path found is the shortest.

## Author
**Nabeel Mirza**
BS Artificial Intelligence, SZABIST Islamabad
GitHub: [@nabeelmirza1105-a11y](https://github.com/nabeelmirza1105-a11y)

## Acknowledgements
Starter code from CS50 AI. Data courtesy of IMDb.