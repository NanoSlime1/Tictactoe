# Tic-Tac-Toe

![C#](https://img.shields.io/badge/C%23-purple?logo=csharp)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-blue)

A console Tic-Tac-Toe game written in C#.
My learning project from 2022.

## Features
- Play against the computer or with a friend on one PC
- Player accounts with login and rating
- Choose an opponent from the list or create a new one
- Stats and game history for every player

## Example
```
Current Player: Vlad

|     |     |     |
|  X  |  -  |  O  |
|     |     |     |
-------------------
|     |     |     |
|  -  |  X  |  -  |
|     |     |     |
-------------------
|     |     |     |
|  O  |  -  |  -  |
|     |     |     |
```

## How to play
Positions on the board are numbered 1–9:
```
1 | 2 | 3
4 | 5 | 6
7 | 8 | 9
```

## How to run
1. Open `Project.sln` in Visual Studio or Rider.
2. Press Run.

## Code structure
| File | Description |
|---|---|
| `GameSession.cs` | Session with players and menu commands |
| `Game.cs` | Base game: board, moves, win check |
| `GameWithComputer.cs` / `GameWithFriend.cs` | Game modes (inheritance) |
| `PlayerAccount.cs` / `GameHistory.cs` | Players, stats and history |
| `Menu.cs` | Console screens |
