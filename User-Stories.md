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