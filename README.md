# Connect Four in C#

A Connect Four game for the terminal, with special discs, adjustable board sizes, a computer opponent and saved games.

## Features

- Play against another person or the computer
- Choose a board from 6 x 7 up to 100 x 100. The number of discs in a row needed to win grows with the board
- Save a game to a JSON file and load it later
- Run a list of moves from the command line to test the game logic

## Discs

Type a letter and a column number, such as `O4`.

| Disc | Letter | What it does |
|---|---|---|
| Ordinary | `O` | Falls to the lowest free space |
| Boring | `B` | Clears the column and lands at the bottom |
| Magnetic | `M` | Pulls your nearest disc below it up by one space |

Each player gets two boring and two magnetic discs. The computer takes a winning move when it has one, and otherwise plays at random.

## Built with

C# and .NET 8, using only the standard library.

## Run it

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
cd connect4
dotnet run
```

During a game, type `help`, `save` or `exit`.

To play a list of moves automatically:

```bash
dotnet run -- --test O1,O2,O1,O2,O1,O2,O1
```

## What I learned

This project is how I learned C#.

## About

Built for IFN584 at QUT.
