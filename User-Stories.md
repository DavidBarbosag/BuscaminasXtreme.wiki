# User Stories

## Mine Disarming

As a player,  
I want to be able to disarm mines placed on the board,  
So that I have a strategic chance to move forward without losing.

Acceptance Criteria:  
* If a mine is correctly disarmed, it can be stepped on without consequences.  
* If the tile is not a mine, it is still marked but does not add to the player's score.  
* The mark can be removed.

---

## Explored Map Visualization

As a player,  
I want to visualize the cells that are already uncovered and those that are yet to be explored,  
So I can better plan my next moves.

Acceptance Criteria:  
* Explored cells must be shown with a different color or symbol.  
* Cells with disarmed or placed mines must be clearly marked.  
* Unmarked cells must remain hidden.

---

## Display of Adjacent Mines Count

As a player,  
I want to see how many mines are around a cell when I explore it,  
So I can make more informed decisions when moving.

Acceptance Criteria:  
* When exploring a cell without a mine, it should show the number of adjacent mines.  
* If there are no adjacent mines, that should also be indicated.  
* This information must update dynamically with each move.

---

## Win or Loss Logic

As a player,  
I want the game to determine whether I won or lost based on my actions,  
To have a clear resolution to each match.

Acceptance Criteria:  
* The game ends when all mines are marked or all players are dead.  
* A clear win or loss message must be displayed.  
* The system must block further actions once the match is over.

---

## Game Lobby Access

As a player,  
I want to enter a lobby where I can find game sessions,  
So I can easily join available multiplayer games.

Acceptance Criteria:  
* The player must be able to enter a lobby from the main menu.  
* The lobby must allow joining or creating a new game.  
* Joining a game requires a unique code.

---

## High System Availability

As an administrator,  
I want the system to have high availability through load balancing,  
To ensure the game is always accessible, even with many users.

Acceptance Criteria:  
* There must be a load balancer that distributes requests between services.  
* If a service fails, another must take its place without affecting user experience.  
* The system must allow horizontal scaling of microservices.

---

## Real-Time Movement

As a player,  
I want my movements and actions to be reflected in real time,  
So the gameplay is as accurate and fair as possible.

Acceptance Criteria:  
* There must be a mechanism to synchronize movements.  
* The use of WebSockets is mandatory for this feature.

---

## Scoring System

As a player,  
I want my score to update when I correctly mark mines,  
So I can compete with other players.

Acceptance Criteria:  
- Correctly marking a mine adds 1 point to the player.  
- Unmarking a mine subtracts 1 point.  
- The score remains persistent throughout the match.  
- The score is displayed on the leaderboard.

---

## Game Mode Switching

As a player,  
I want to switch between normal and tactical mode,  
So I can place mines while in tactical mode.

Acceptance Criteria:  
- Normal mode ('N') only allows marking.  
- Tactical mode ('T') allows placing mines.  
- The change must be reflected immediately.  
- There must be a visual indicator of the current mode.

---

## Strategic Mine Placement

As a player,  
I want to place mines in specific positions,  
To create defensive/offensive strategies.

Acceptance Criteria:  
- Mines can only be placed in adjacent cells.  
- Mines cannot be placed where other elements exist.  
- Each placed mine reduces the available mine count.  
- There must be visual feedback when placing mines.

---

## Switching Between Normal/Tactical Mode

As a player,  
I want to switch between normal and tactical mode using the 'P' key,  
So I can alternate between moving and placing mines strategically.

Acceptance Criteria:  
- Pressing 'P' toggles between 'N' (normal) and 'T' (tactical) modes.  
- In normal mode, only movement (WASD) is allowed.  
- In tactical mode, only mine placement (arrow keys) is allowed.  
- The change must be reflected immediately.

---

## Movement with WASD

As a player,  
I want to move around the board using the WASD keys,  
To navigate strategically while avoiding mines.

Acceptance Criteria:  
- W: move up (↑)  
- A: move left (←)  
- S: move down (↓)  
- D: move right (→)  
- Movement is blocked if there's a collision with another player.  
- Movement must be in real time.

---

## Mine Placement with Arrow Keys

As a tactical mode player,  
I want to place mines using the arrow keys,  
To create strategic minefields.

Acceptance Criteria:  
- ↑ Arrow: place mine above  
- ← Arrow: place mine to the left  
- ↓ Arrow: place mine below  
- → Arrow: place mine to the right  
- Only works in tactical mode ('T')  
- Must consume one mine from the inventory

---

## Marking Elements with Arrow + Shift

As a player,  
I want to mark/unmark adjacent cells using arrow keys + Shift,  
To indicate dangers or set traps.

Acceptance Criteria:  
- ↑ Arrow: mark/unmark above  
- ← Arrow: mark/unmark left  
- ↓ Arrow: mark/unmark below  
- → Arrow: mark/unmark right  
- Alternates between marked/unmarked states  
- Correctly marking mines adds/subtracts points

---

## Mode Switching with P Key

As a player,  
I want to switch between modes (tactical or normal),  
So I can access different game controls.

Acceptance Criteria:  
- Pressing the 'P' key switches modes  
- Normal mode allows only tile marking  
- Tactical mode allows only mine placement
