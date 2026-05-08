## Personas
**Players:**

<img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/persona_image/user1.png" width="500"><img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/persona_image/user2.png" width="500/">

**Administrators:**

<img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/persona_image/admin1.png" width="500"><img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/persona_image/admin2.png" width="500/">


## Job Stories
_**Casual Player**_

When I open the website for the first time I want to join a game using a simple code so that I can start playing straight away without needing to sign up.

When I am playing a game  
I want it to clearly show whose turn it is so that I do not accidentally make the wrong move.

When I place a move on the board I want the board to update instantly so that both players always see the same game state.

When a game finishes I want the winner or draw result to be shown clearly so that I immediately know the outcome of the match.

When using the platform I want the layout and controls to feel simple and easy to understand so that I can focus on the game instead of figuring out the interface.


_**Returning Player**_

When I finish playing a game  
I want the result to be saved automatically so that I can look back at previous matches later on.

When I come back to the platform I want to view previous results and top players so that the game feels more competitive and replayable.

When I want another round after a game ends I want a quick rematch option so that I can continue playing without creating a completely new session.

When I join a live game I want moves and turns to stay properly synchronised so that the gameplay feels fair for both players.

When I revisit the website I want it to be quick and easy to start another game so that I do not waste time going through too many steps.


_**Host / Organiser**_

When I create a new game I want to get a game code quickly so that I can send it to other players without delays.

When players are joining the game I want the game session to update correctly for everyone so that nobody gets confused about what is happening.

When a game ends I want the system to save the result automatically so that I do not need to keep track of scores manually.

When organising a game session I want the platform to be easy for new players to use so that I do not have to constantly explain how everything works.

When several people are using the platform at once I want the website to stay responsive and stable so that games can continue smoothly without interruptions.

## User Stories

**US1 - Create a Game**

As a player I want to create a new game session so that another player can join and play with me.

_**Acceptance Criteria**_
- A game code is generated when a game is created.
- The game code is unique.
- The player is automatically added to the game.
- The game waits for another player to join.




**US2 - Join a Game**

As a player I want to join a game using a code so that I can play with another person online.

_**Acceptance Criteria**_
- User can enter a game code.
- Invalid game codes display an error message.
- Full games cannot be joined.
- Player joins the correct game session.




**US3 - Live Board Updates**

As a player I want the game board to update live so that both players always see the same game state.

_**Acceptance Criteria**_
- Moves appear for both players without refreshing the page.
- Turn changes update correctly.
- Board state stays synchronised between players.
- Invalid moves are rejected.




**US4 - Turn Validation**

As a player I want turns to be enforced correctly so that the game remains fair.

_**Acceptance Criteria**_
- Players can only move during their turn.
- Occupied cells cannot be selected.
- Turn changes after a valid move.
- Invalid actions display an error message.




**US5 - Win and Draw Detection**

As a player I want the game to detect wins and draws automatically so that matches end correctly.

_**Acceptance Criteria**_
- Row wins are detected correctly.
- Column wins are detected correctly.
- Diagonal wins are detected correctly.
- Draws are detected when the board is full.
- No further moves are allowed after the game ends.




**US6 - Game Results**

As a player I want completed game results to be saved so that I can view previous matches later.

_**Acceptance Criteria**_
- Winner information is stored after the game finishes.
- Draw results are stored correctly.
- Previous game results can be viewed.
- Results display player names and outcomes.




**US7 - Leaderboard**

As a player I want to view a leaderboard so that I can compare my performance with others.

_**Acceptance Criteria**_
- Leaderboard displays players and win totals.
- Leaderboard updates after completed games.
- Results are sorted correctly.
- Empty leaderboards display a clear message.




**US8 - Rematch Option**

As a player I want a rematch option after a game ends so that I can quickly play another round.

_**Acceptance Criteria**_
- Rematch button appears after the game finishes.
- Board resets correctly for the new round.
- Player information stays connected to the session.
- Previous results are still saved.




**US9 - Accessibility and Usability**

As a user I want the platform to be simple and accessible to use so that I can play without unnecessary difficulty.

_**Acceptance Criteria**_
- Buttons and text are clearly visible.
- Important controls have labels.
- Error messages are easy to understand.
- Layout remains readable on different screen sizes.
- Navigation is simple and consistent.




**US10 - Validation and Error Handling**

As a player I want invalid actions to be handled properly so that the application does not break during gameplay.

_**Acceptance Criteria**_
- Empty player names are rejected.
- Invalid game codes are rejected.
- Full games cannot be joined.
- Invalid moves display clear error messages.
- Application remains stable after invalid input.