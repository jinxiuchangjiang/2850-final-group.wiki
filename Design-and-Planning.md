## Website Function Design
In the initial design phase, we first established the basic functions of the website.

### Mainly Includes:

****Functions For Players':****

* ****Account:**** register, log in, change password

* ****Games:**** browse list, view details, play, favorite/unfavorite, search

* ****Friends:**** search, add/delete

* ****Room:**** create room, join room, ready/start game, invitation friend

* ****Match:**** in-game operations, win/loss determination, surrender, exit midway

* ****Personal Center:**** view favorites library, match statistics, edit profile

****Functions For Administrators':****

* ****Game Management:**** List/Delist, search, edit information (name, cover, rules, etc.).

* ****Player Management:**** Ban/Unban accounts, search player information.

* ****Room Management:**** View the number of online rooms.

* ****Data Statistics:**** User statistics, game quantity statistics.

### Additional ideas (implemented in the future)
****Player information transmission function：****
* ****Preset quick phrases：**** 'Follow me', 'Help', 'Thank you', 'Well played', click to send.

* ****Emoticon/action system：**** Waving, clapping, dancing, etc., visual feedback only.

## Website Visual Design
Use design software to initially design the style and visuals of the webpage.

 <img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_1.png" width="500"><img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_2.png" width="500"/>

 <img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_3.png" width="500"><img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_4.png" width="500"/>

<img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_5.png" width="500"><img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/UI_design_image/page_6.png" width="500/">

## Technical Planning

### Frontend:
* **Technology:** Vanilla JS + HTML/CSS
* **Reason:** No build tools required; static files are served directly by Spring Boot, keeping deployment simple and eliminating framework dependencies.

### Backend:
* **Technology:** Kotlin + Spring Boot
* **Reason:** Statically typed language catches errors at compile time; Spring Boot provides built-in support for security, JPA, and WebSocket with minimal configuration.

### Database:
* **Technology:** H2 + Spring Data JPA
* **Reason:** Embedded database requires no separate installation and works out of the box during development; JPA abstracts SQL differences, making migration to MySQL or PostgreSQL a config-only change.

### Real-time:
* **Technology:** Spring WebSocket
* **Reason:** Runs in the same process as the backend with no additional middleware; supports room-based broadcasting to meet the low-latency messaging requirements of multiplayer board games.

## Database Diagram







## High-Level Architecture Overview
* The platform adopts a host + iframe sandbox architecture, keeping game logic fully decoupled from the platform. The Spring Boot backend relays moves between players in real time via WebSocket, with JWT securing all API endpoints. The layered structure makes it straightforward to add new game types without modifying the platform.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PLATFORM (index.html)                        │
│              style.css · app.js · data.js                           │
│         Auth · Lobby · Room · Friends · History · Admin Panel       │
│                                                                     │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │               GAME IFRAME (gomoku.html …)                   │   │
│   │   Self-contained game logic, unaware of the platform        │   │
│   │   1. postMessage  ←  platform pushes player info on start   │   │
│   │   2. WebSocket    ←  real-time moves relayed by backend     │   │
│   └─────────────────────────────────────────────────────────────┘   │
└──────────────┬──────────────────────────────┬───────────────────────┘
               │ postMessage                  │ every HTTP request
               │ (game over detected)         ▼
               │                  ┌───────────────────────────┐
               │                  │         SECURITY          │
               │                  │  JwtAuthFilter            │
               │                  │  JwtService               │
               │                  │  OBGUserDetailsService    │
               │                  └─────────────┬─────────────┘
               │                                │ authenticated request
               ▼                                ▼
   records PlayHistory          ┌────────────────────────────────────────────┐
   updates room status          │               CONTROLLERS                  │
                                │  AuthController      UserController        │
                                │  RoomController      FriendController      │
                                │  GameController      TagController         │
                                │  AdminGameController AdminUserController   │
                                │  AdminStatsController                      │
                                └───────────────────┬────────────────────────┘
                                                    │ calls
                                ┌───────────────────V────────────────────────┐
                                │            SERVICES                        │
                                │  GameRelayWebSocketHandler                 │
                                │  GameSessionService                        │
                                │  OnlineTracker                             │
                                │  UploadService                             │
                                └───────────────────┬────────────────────────┘
                                                    │ WebSocket
                                ┌───────────────────V────────────────────────┐
                                │           WEBSOCKET RELAY                  │
                                │  ws://host/ws/relay?roomId=<id>&token=<JWT>│
                                │  PLAYER_JOINED · PLAYER_LEFT · ROOM_READY  │
                                │  OBG_GAME_OVER · PING                      │
                                └───────────────────┬────────────────────────┘
                                                    │ calls
                                ┌───────────────────V────────────────────────┐
                                │             REPOSITORIES                   │
                                │  UserRepository      GameRepository        │
                                │  GameRoomRepository  RoomPlayerRepository  │
                                │  FriendshipRepository LikedGameRepository  │
                                │  PlayHistoryRepository TagRepository       │
                                └───────────────────┬────────────────────────┘
                                                    │ queries via Spring Data JPA
                                ┌───────────────────V────────────────────────┐
                                │            DATABASE (H2)                   │
                                │  users · games · game_tags · tags          │
                                │  game_rooms · room_players · friendships   │
                                │  liked_games · play_history                │
                                └───────────────────┬────────────────────────┘
                                                    │ maps rows to
                                ┌───────────────────V────────────────────────┐
                                │            ENTITIES / DTOs                 │
                                │  User · Game · Tag · GameRoom · RoomPlayer │
                                │  Friendship · LikedGame · PlayHistory      │
                                │  GameDto · RoomDto · FriendDto · UserDto   │
                                └────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      GENERAL INFRASTRUCTURE                         │
│   FRONTEND → SECURITY FILTER → CONTROLLERS → SERVICES → JPA → H2    │
└─────────────────────────────────────────────────────────────────────┘
```



