## Overview: 

Functional tests were conducted on the platform to evaluate whether players could play the game normally, collect games, create rooms, exit rooms, manage game friends, etc. At the same time, the core functions of the administrator end were also tested, including: game release and removal management, game information editing, player account status management, etc. Any issues were identified and updates were made.

## Test Instructions：
Before the start of this test, the following contents have been confirmed with the participants: 
* The participants are aware that the purpose of this test is to evaluate the core usage process of the game platform, and they have voluntarily participated. 
* Participants can contact the researchers at any time via zrxp7066@leeds.ac.uk to request the deletion of their test data or to withdraw from the test.
* The test will not cause any harm to the participants themselves.
* Participants confirmed that they had no physical or cognitive impairments that would affect their ability to perform any task operations (such as color vision abnormalities, difficulty in fine hand movements, etc.)

### Tasks:

1. Create an account and log in.
2. Click on the game on the platform, click the "Save" button, and view the game collection.
3. Create a room or join a room.
4. Win or lose the game, concede during the game, view game history records.
5. View the game details page: Confirm whether the game introduction, rules, ratings, etc. are displayed correctly.
6. Search/sort games: Search for games by name or category, and verify the results are accurate.
7. Manage personal information: Modify the avatar, nickname, signature, and check if the information can be saved and synchronized.

### Actual operation settings:
* In the testing environment, one type of game (gomoku) has been pre-installed. Each game comes with basic data such as introduction, rules, and scores. 
* The test accounts of the participants already have a simulated historical game record (a victory from yesterday) inside, which makes it convenient to view the historical record function as it already has the relevant data. 
The game room function requires at least two players. During the test, the researchers will use another account as a partner to complete the "create/join room" and "declare victory/loss" operations. 
* The test environment is [PC web version], and the browser used is the latest version of Chrome. Screen recording is only for internal analysis.

## Test questions and resolution records
### Module 1: User Account

***Q-001: Unlike button returns network error***

**Problem**
Clicking the "Unlike" button triggers a `network error` and the game is not removed from the liked list.

**Root Cause**
Spring Data JPA's derived delete method `deleteByUser_IdAndGame_Id()` requires a transaction context to execute. Without `@Transactional` on the calling method, Spring throws a `TransactionRequiredException` at runtime, which causes a 500 response. The frontend receives a malformed response, JSON parsing fails, and the error surfaces as "Network error".

**Solution**
Add `@Transactional` to the `unlike()` method in `LikedGameController`:
```kotlin
@DeleteMapping("/{gameId}")
@Transactional
fun unlike(@PathVariable gameId: Long, p: Principal): ResponseEntity<ApiResponse<Unit>>
```

***Q-002: Delete account returns network error***

**Problem**
Clicking "Delete Account" returns a `network error` and the account is not deleted.

**Root Cause**
`userRepo.deleteById(userId)` fails with a referential integrity constraint violation because other tables (`game_rooms`, `room_players`, `liked_games`, `play_history`, `friendships`) all have foreign key references pointing to the `users` table. Deleting the user row directly violates these constraints.

**Solution**
Delete all referencing rows in the correct order before deleting the user row. Add a `purgeUserData()` method that executes:
1. Delete `liked_games` by user
2. Delete `play_history` by user
3. Delete `friendships` by user
4. Delete `room_players` by user
5. Find all rooms hosted by this user → delete their `room_players` → delete the rooms
6. Delete the `user` row

Mark `deleteMe()` and `purgeUserData()` with `@Transactional`.

***Q-003: Sidebar display name does not update after editing full name***

**Problem**
After a player changes their Full Name in the profile editor, the name shown under the avatar in the left sidebar does not update until the page is refreshed.

**Root Cause**
`loadProfile()` was setting `sb-uname` to `u.username` instead of `u.fullName`. Since the username never changes, the sidebar appeared to not update.

**Solution**
Change the line in `loadProfile()`:
```javascript
// Before
document.getElementById('sb-uname').textContent = u.username;
// After
document.getElementById('sb-uname').textContent = u.fullName || u.username;
```
Also update `startApp()` to apply the same logic on initial load.

***Q-004: Friends list displays username instead of full name***

**Problem**
The friends list shows each friend's `username` as the primary label instead of their `fullName`, which is the display name visible to other players across the platform.

**Root Cause**
The friend card renderer in `loadFriends()` used `f.username` as `fr-name` and `f.fullName` as `fr-sub`.

**Solution**
Swap the two fields:
```javascript
// Before
`<div class="fr-name">${f.username}</div>
 <div class="fr-sub">${f.fullName}</div>`
// After
`<div class="fr-name">${f.fullName || f.username}</div>
 <div class="fr-sub">@${f.username}</div>`
```

---

### Module 2: Admin

***Q-005: Admin cannot delete user accounts***

**Problem**
Clicking the Delete button on a user in the admin panel has no effect; the user row is not removed.

**Root Cause**
Same FK constraint issue as BUG-002. The admin delete endpoint called `userRepo.deleteById()` directly without first cleaning up referencing rows in other tables.

**Solution**
Reuse the `purgeUserData()` method from `UserController` in `AdminUserController.delete()`:
```kotlin
@DeleteMapping("/{id}")
@Transactional
fun delete(@PathVariable id: Long): ResponseEntity<ApiResponse<Unit>> {
    if (!userRepo.existsById(id)) return ResponseEntity.notFound().build()
    userController.purgeUserData(id)
    userRepo.deleteById(id)
    return ResponseEntity.ok(ApiResponse(true, "Deleted"))
}
```

> **Note:** Per later requirements, the admin delete endpoint was intentionally removed. Admins can only ban/unban users. This fix documents the original technical problem.

***Q-006: Replacing a PDF rules file does not delete the old file from disk***

**Problem**
When an admin uploads a new rules PDF for a game, the old file remains on disk indefinitely. Over time this wastes storage.

**Root Cause**
The `uploadRules()` endpoint overwrote the `rulesPdfUrl` field in the database but never deleted the old physical file from the uploads directory.

**Solution**
Add a `deleteFile(url: String?)` method to `UploadService` that resolves the URL path back to a filesystem path and calls `Files.deleteIfExists()`. Call it before saving the new file in every upload endpoint (`uploadCover`, `uploadGameFile`, `uploadRules`):
```kotlin
uploadService.deleteFile(g.rulesPdfUrl)   // remove old file first
val url = uploadService.saveFile(f, "rules")
```

> **Note:** The PDF feature was subsequently removed entirely from the platform per requirements. This fix was applied to the cover image and game file upload endpoints which remain active.

***Q-007: Online status not shown in admin user table***

**Problem**
The admin Users page had no way to see which users are currently online.

**Root Cause**
`AdminUserController` did not inject `OnlineTracker`, so `UserDto.isOnline` was always `false`.

**Solution**
Inject `OnlineTracker` into `AdminUserController` and call `onlineTracker.isOnline(uid)` when building each `UserDto`. Add an Online column to the admin users table in `index.html`.

---
### Module 3: Room System


***Q-008: User can create multiple rooms for the same game***

**Problem**
A player can create a room, navigate to the game list and back, and create another room for the same game. This leaves orphaned rooms.

**Root Cause**
The `create()` endpoint had no check for whether the requesting user already had an active room for the given game.

**Solution**
Add a query to `GameRoomRepository` that checks for an existing WAITING room for this user and game:
```kotlin
@Query("SELECT r FROM GameRoom r JOIN RoomPlayer rp ON rp.room.id = r.id WHERE rp.user.id = :userId AND r.game.id = :gameId AND r.status = 'WAITING'")
fun findActiveRoomByUserAndGame(...): List<GameRoom>
```
If the result is non-empty, return HTTP 400: `"You already have an open room for this game"`.

***BUG-009: Room not closed when host leaves***

**Problem**
When the host leaves a room and no players remain, the room continues to appear in the room list.

**Root Cause**
The `leave()` endpoint did not check the player count after removal. It transferred the host role but never set `status = CLOSED` when the room became empty.

**Solution**
After deleting the `RoomPlayer` row, count remaining players:
- If count == 0: set `room.status = CLOSED`
- If count > 0 and leaver was host: transfer host to `remaining.first().user`, set status back to `WAITING`


***Q-010: Player in a full/playing room cannot rejoin after navigating away***

**Problem**
If a player accidentally navigates away while a game is in progress, the room shows "Full" and they cannot return to the game. The room card shows no rejoin option.

**Root Cause**
The `join()` endpoint rejected all requests when `currentPlayers >= maxPlayers`, including from players who were already room members. The room list also had no "Return to Game" button for rooms where `isMember == true`.

**Solution**
In `join()`, check if the user is already a `RoomPlayer` before applying the capacity check:
```kotlin
val alreadyIn = roomPlayerRepo.existsByRoom_IdAndUser_Id(room.id, user.id)
if (!alreadyIn) {
    if (room.currentPlayers >= room.maxPlayers) return 400 "Room is full"
    // password check ...
}
```
The backend also returns `isMember: true` in `RoomDto` for rooms the caller is in. The frontend shows **Return to Game** / **Return to Lobby** buttons for those rooms.

***Q-011: Other player cannot see when a player joins or leaves the lobby***

**Problem**
When Player B joins a room that Player A created, Player A's lobby screen does not update to show Player B. Player counts and player lists are stale until manual page refresh.

**Root Cause**
There was no real-time sync mechanism for lobby state. The frontend had no polling for `GET /api/rooms/{id}`.

**Solution**
- Add `GET /api/rooms/{id}` endpoint that returns the full current room state.
- In `app.js`, `startLobbyPoll()` calls this endpoint every 2 seconds while the lobby screen is active.
- `stopLobbyPoll()` is called when navigating away or entering the game.

***Q-012: Private room password check not enforced***

**Problem**
After creating a private room with a password, other players could join without entering the password.

**Root Cause**
The `join()` endpoint had a conditional that only checked the password when `room.passwordHash != null`. In cases where the hash existed, the check was correct, but the frontend was not always sending the password field. Additionally the create endpoint did not require a password when `privacy == PRIVATE`.

**Solution**
Two-layer enforcement:
1. Backend `create()`: return 400 if `privacy == "PRIVATE"` and `password` is blank.
2. Backend `join()`: for new members joining a PRIVATE room, return 403 if password is missing or incorrect — regardless of whether `passwordHash` is null.

***Q-013: "Room is not in waiting state" error after returning to lobby***

**Problem**
After a game ends and a player clicks "Return to Lobby", the room shows an error state and the player cannot start a new round.

**Root Cause**
`GameSessionService.recordGameEnd()` sets the room status to `ENDED`. When a player then called `join()` again to re-enter the lobby, the backend computed the player count, saw it was at capacity, and set status back to `PLAYING` — skipping the WAITING phase. The lobby poll then immediately triggered `enterGame()` again.

**Solution**
Add a dedicated `POST /api/rooms/{id}/reset` endpoint that:
- Sets `room.status = WAITING`
- Sets all `RoomPlayer.isReady = false`
- Returns the updated room DTO

`goReturnLobby()` in `app.js` calls this endpoint before re-entering the lobby, so all players start with a clean not-ready state.


---
### Module 4: Gameplay


***Q-014: Uploaded game files cannot be played***

**Problem**
After an admin uploads a `.html` game file, players are unable to start the game. The game iframe loads a blank page.

**Root Cause**
The seeded Gomoku game in `AppConfig.kt` had `gameFileUrl = null`. When `enterGame()` ran `iframe.src = g.gameFileUrl || ''`, the iframe received an empty string, which loads the current page in the iframe and never triggers `OBG_INIT`.

**Solution**
Copy `gomoku.html` into `src/main/resources/static/games/` so Spring Boot serves it statically. Update the seeder to set `gameFileUrl = "/games/gomoku.html"`. Add a fallback in `enterGame()`:
```javascript
const gameUrl = g.gameFileUrl || '/games/gomoku.html';
```

***Q-015: Play history is not recorded after a game***

**Problem**
After finishing a game, the Play History tab shows no entries.

**Root Cause**
Directly linked to BUG-014. Because the game iframe never loaded, `OBG_INIT` was never sent, the WebSocket relay never connected, and `OBG_GAME_OVER` was never sent to the backend. `GameSessionService.recordGameEnd()` was therefore never called.

**Solution**
Fixed by resolving BUG-014 (game file now loads correctly). `gomoku.html` calls `notifyGameOver(winnerUid)` at game end, which sends `OBG_GAME_OVER` via WebSocket to the relay. The relay handler calls `sessionService.recordGameEnd()`, which writes a `PlayHistory` row with the result.

***Q-016: Play history does not show win/loss/draw result***

**Problem**
The Play History table displayed only game title, date, and duration. There was no column showing whether the player won or lost.

**Root Cause**
The `PlayHistory` entity had no `result` field. `recordGameEnd()` did not record per-player outcomes.

**Solution**
Add `result: String = "UNKNOWN"` to the `PlayHistory` entity. Update `recordGameEnd()` to compute each player's result:
```kotlin
val result = when {
    winnerUid == null -> "DRAW"
    winnerUid == uid  -> "WIN"
    else              -> "LOSS"
}
```
Add a Result column to the history table rendered with colour-coded badges (green WIN, red LOSS, yellow DRAW).

***Q-017: No resign/surrender button during gameplay***

**Problem**
Players had no way to concede a game gracefully. The only option was to close the browser or navigate away, which caused abnormal room state.

**Root Cause**
Resign functionality was not implemented in `gomoku.html`.

**Solution**
- Add a Resign button in `gomoku.html` that calls `sendResign()`.
- `sendResign()` broadcasts `{ type: 'RESIGN' }` via WebSocket.
- The relay forwards it to all room members.
- On receiving `RESIGN`, each client determines the winner (`fromUid` is the resigner, the other player wins) and shows the appropriate overlay.
- Only the winner calls `notifyGameOver()` to avoid duplicate history records.

***Q-018: After resigning, the losing player sees no "Return to Lobby" button***

**Problem**
When a player resigns, they see a "You Lost" overlay but no button to return to the lobby. The player is stuck.

**Root Cause**
In the `RESIGN` case handler, only `iWon` players called `notifyGameOver()`, which sends `OBG_GAME_OVER` to the parent platform via `postMessage`. The losing player never sent this message, so the platform's `onGameMessage` handler never fired and the game-over modal never appeared.

**Solution**
The losing player must also notify the platform UI, without notifying the backend (to avoid double recording):
```javascript
if (iWon) {
    notifyGameOver(winnerUid);   // notifies both backend (WS) and platform UI
} else {
    // Notify platform UI only — backend already notified by the winner
    window.parent.postMessage({ type: 'OBG_GAME_OVER', winner: winnerUid }, '*');
}
```

***Q-019: When one player disconnects, results shown are inconsistent***

**Problem**
When Player A disconnects mid-game, Player A sees "Disconnected" in the game UI while Player B sees a Win overlay. No clear disconnect message is shown.

**Root Cause**
When the WebSocket closed unexpectedly, `ws.onclose` in `gomoku.html` only updated a local status bar. It did not notify the parent platform, so no game-over modal appeared for Player A. Player B received `PLAYER_LEFT` from the relay and correctly showed "You Win!", but there was no indication that the opponent had disconnected.

**Solution**
In `ws.onclose`, when the game is still active, send `OBG_GAME_OVER` with `disconnected: true` to the parent:
```javascript
ws.onclose = () => {
    if (gameStatus === 'PLAYING') {
        gameStatus = 'ENDED';
        window.parent.postMessage({ type: 'OBG_GAME_OVER', winner: null, disconnected: true }, '*');
    }
};
```
The `PLAYER_LEFT` message in `handleMsg()` shows "You Win! Opponent disconnected." to the remaining player and calls `notifyGameOver(myUid)`.

***Q-020: Gomoku stones drift left after placement***

**Problem**
After placing a stone on the board, the stone visually shifts to the left instead of remaining centered on the grid intersection.

**Root Cause**
Stones were rendered as flex children of `.cell` alongside `.star-dot` elements. Both being flex children caused the flex layout to arrange them side-by-side, offsetting the stone from the centre.

**Solution**
Change stones to `position: absolute` with a centring transform, so they overlay the cell independently of other children:
```css
.stone {
    position: absolute;
    width: 28px; height: 28px;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    z-index: 2;
}
```
Also hide `.star-dot` when a stone is placed on that cell, and restore it when the stone is removed.

***Q-021: Board does not reset between game rounds***

**Problem**
After a game ends and players return to the lobby for a rematch, the previous game's stones remain visible on the board when a new game starts.

**Root Cause**
`enterGame()` reloaded the same iframe URL. If the iframe was already pointing to the same URL, `onload` did not fire again and `OBG_INIT` was not re-sent. Even when it did fire, `gomoku.html` initialised a new board DOM but the old board state persisted in memory.

**Solution**
Add a `resetBoard()` function in `gomoku.html` that clears the `board` array, rebuilds the DOM via `buildBoard()`, and resets all game state variables. Call `resetBoard()` at the start of the `ROOM_READY` handler so the board is always clean when a new round begins.

***Q-022: Players can enter game without clicking Ready***

**Problem**
The game started (iframe loaded) even when players had not clicked the Ready button. This allowed idle players to be pulled into games without any input.

**Root Cause**
The lobby poll's auto-start condition only checked `r.status === 'PLAYING'`, which was set by the WebSocket relay when all players connected — not by the ready system. The two systems were operating independently.

**Solution**
Change the auto-start trigger in the lobby poll to check the ready state instead of room status:
```javascript
const allReady = r.players.length >= 2 && r.players.every(p => p.isReady);
if (allReady) { stopLobbyPoll(); enterGame(); }
```
Remove the host "Start Game" button entirely. The game starts automatically the moment all players mark themselves as ready.

---
### Module 5: Friends System


***Q-023: Friend online status always shows "Offline"***

**Problem**
All friends appeared as offline even when they were actively using the platform.

**Root Cause**
`OnlineTracker` was based on WebSocket relay connections only. Players browsing the lobby, profile, or other sections had no active relay connection, so they were never marked online. The heartbeat endpoint existed but was not wired up in the frontend.

**Solution**
Switch `OnlineTracker` to a time-based heartbeat approach:
- `POST /api/users/me/heartbeat` is called every 30 seconds by the frontend.
- `OnlineTracker.seen(uid, status)` stores a timestamp + status (`IDLE` or `IN_GAME`).
- A user is online if their last heartbeat was within 90 seconds.
- The heartbeat body carries `{ "status": "IDLE" }` or `{ "status": "IN_GAME" }` based on which screen is active, enabling three-state presence.

***Q-024: Friend status has insufficient granularity for invite logic***

**Problem**
The friend list showed only Online/Offline. There was no way to distinguish friends who were idle (invitable) from friends who were already in a game (not invitable).

**Root Cause**
`OnlineTracker` stored only a boolean. `FriendDto` had only `isOnline: Boolean`.

**Solution**
Add a `Status` enum to `OnlineTracker` (`OFFLINE`, `IDLE`, `IN_GAME`). Add `status: String` to `FriendDto`. The frontend renders three distinct states:
- `IDLE` → green dot, "Online", Invite button active (only if caller is in a room)
- `IN_GAME` → orange dot, "In Game", disabled "In Game" button
- `OFFLINE` → grey dot, "Offline", disabled "Offline" button

***Q-025: Sent friend requests have no visible pending state***

**Problem**
After sending a friend request, the sender had no way to know the request had been delivered. The sent request was invisible on their side.

**Root Cause**
There was no endpoint to retrieve outgoing pending requests, and the friends list only showed accepted friends.

**Solution**
Add `GET /api/friends/sent` that returns `SentRequestDto` for all `PENDING` friendships where the caller is the requester. Add a `SentRequestDto` data class. The friends page renders sent requests as a separate section below the friends list with a "Pending" badge.

***Q-026: No way to remove a friend***

**Problem**
The friends list had no delete or remove option. Once added, a friendship could not be ended.

**Root Cause**
No delete endpoint existed for friendships.

**Solution**
Add `DELETE /api/friends/{uid}` that uses a `@Modifying` JPQL query to delete the friendship row in both directions:
```kotlin
@Modifying
@Query("DELETE FROM Friendship f WHERE (f.requester.id = :a AND f.addressee.id = :b) OR (f.requester.id = :b AND f.addressee.id = :a)")
fun deleteBetween(@Param("a") a: Long, @Param("b") b: Long)
```
Add a "Remove" button to each friend card in the frontend.

***BUG-027: Friend invite button requires password for private rooms***

**Problem**
When inviting a friend to join a private room, the friend was asked to enter the room password in the join modal. This broke the invite flow — the whole point of an invite is to bypass the password.

**Root Cause**
`join()` applied the password check to all new joiners regardless of how they arrived at the join endpoint.

**Solution**
Add an `inviteBypass: Boolean` query parameter to `POST /api/rooms/{id}/join`. When `inviteBypass=true`, skip the password check for private rooms. The invite system uses this flag:
```
POST /api/rooms/${roomId}/join?inviteBypass=true
```

---
### Module 6: Build / Compilation

***Q-028: `OnlineTracker.ping()` and `OnlineTracker.disconnect()` are unresolved references***

**Problem**
`GameRelayWebSocketHandler.kt` called `onlineTracker.ping(uid)` and `onlineTracker.disconnect(uid)`, but the compiler reported these as unresolved references.

**Root Cause**
The version of `OnlineTracker.kt` in use was generated during an earlier compilation-error fix session. That version only had `seen()` and `isOnline()` — the methods `ping()` and `disconnect()` were added in a later design iteration but not reflected in the file.

**Solution**
Add both methods to `OnlineTracker.kt`:
```kotlin
fun ping(uid: String) {          // called by relay WS on connect
    val current = store[uid]?.status ?: Status.IDLE
    store[uid] = Entry(System.currentTimeMillis(), current)
}

fun disconnect(uid: String) { }  // intentional no-op; timeout handles expiry
```


***Q-029: `password` field in forms is not inside a `<form>` element***

**Problem**
Browser console warns: `[DOM] Password field is not contained in a form`. Screen readers could not detect the login form fields.

**Root Cause**
The auth screens (login, register, admin login) used `<div>` containers with individual `<button onclick="">` elements instead of a proper `<form>` tag. Browsers and screen readers use the `<form>` element to activate form navigation mode, enable Enter-key submission, and enable password manager autofill.

**Solution**
Wrap each auth screen's inputs and submit button in a `<form>` with `onsubmit`:
```html
<form onsubmit="doLogin(); return false;" autocomplete="on">
  <input ... />
  <button type="submit">sign in</button>
</form>
```
This also resolves the screen reader issue where `aria-label` and `sr-only` labels were present but not being announced.


***Q-030: `allow-script` sandbox attribute error in console***

**Problem**
Browser console shows: `Error while parsing the 'sandbox' attribute: 'allow-script' is an invalid sandbox flag`.

**Root Cause**
The `sandbox` attribute on the game `<iframe>` was written as `allow-script` (missing the trailing `s`).

**Solution**
Correct the spelling:
```html
<!-- Before -->
sandbox="allow-script allow-same-origin ..."
<!-- After -->
sandbox="allow-scripts allow-same-origin allow-forms allow-modals allow-popups"
```

***Q-031: `favicon.ico` returns 403 Forbidden***

**Problem**
Browser console logs `GET http://localhost:8090/favicon.ico 403 (Forbidden)` on every page load.

**Root Cause**
Spring Security blocks unauthenticated requests to `/favicon.ico` because no exception was added for it in the security configuration.

**Solution**
Add a `<link>` tag in `index.html` pointing to an existing icon file, so the browser does not attempt to fetch `/favicon.ico` automatically:
```html
<link rel="icon" href="icons/gamepad.svg" type="image/svg+xml"/>
```


***Q-032: Chart.js blocked by tracking prevention***

**Problem**
Admin dashboard charts do not render. Console shows: `Tracking Prevention blocked access to storage for cdn.jsdelivr.net`.

**Root Cause**
Some browsers (Edge with Enhanced Tracking Prevention) block access to storage APIs for third-party CDN scripts, preventing Chart.js from initialising correctly.

**Solution**
Download `chart.umd.min.js` from `cdn.jsdelivr.net` and serve it as a local static file:
1. Save as `static/js/chart.min.js`
2. Update the script tag:
```html
<!-- Before -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<!-- After -->
<script src="js/chart.min.js"></script>
```


## WACG

| Check | Criterion | Level | Pass/Fail | Notes |
|---|---:|---:|---|---|
| K1 | 2.1.1 All actions keyboard accessible | A | Pass | Tested Tab/Enter on all buttons”|
| K2 | 2.4.7 Focus visible | AA | Pass | Visible focus ring on all interactive elements. |
| K3 | No keyboard traps | A | Pass | Can tab out after entering the window.|
| K4 | Logical tab order | A | Pass | Logical tab flow from header → content → footer.|
| K5 | Skip links present | AA | Pass | There is a link "task" that allows people to jump to the record list. |
| F2 | 3.3.1 Errors identified | A | Pass | Error messages shown when required fields empty.|
| F3 | 4.1.2 Name, role, value | A | Pass | Read out "Button/Current Status".|
| D1 | 4.1.3 Status messages | AA | Pass | Screen readers can read it out. |
| D2 | Live regions work | AA | Pass | Dynamic changing content can be read out |
| D3 | Focus management | A | Fail | The focus automatically enters the first operable element of the window. |


