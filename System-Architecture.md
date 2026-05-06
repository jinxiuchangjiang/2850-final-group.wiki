
## Database Diagram
 <img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/diagram_image/database_diagram.png" width="600">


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
## Layer Breakdown
### 1. Frontend Layer
**Main Platform (index.html)**
* **Resources:** style.css, app.js, data.js
* The platform is a single-page application served directly by Spring Boot. All navigation and view switching is handled client-side without a framework.

 | Module | Responsibility |
 |-- | -- |
 | Auth | Registration, login, JWT storage |
 | Lobby | Browse and search games, view game details |
 | Room | Create / join rooms, ready-up, player list |
 | Friends | Send / accept / reject friend requests, online status |
 | History | View personal match records (win / loss / draw) |
 | Admin Panel | Manage games, users, tags; view platform statistics |

**Game Iframe (gomoku.html, future games…)**


### 2.Backend Layer













