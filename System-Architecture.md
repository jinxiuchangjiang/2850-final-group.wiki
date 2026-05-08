
## Database Diagram
 <img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/diagram_image/database_diagram.png" width="700">

## Class Diagram
 <img src="https://github.com/jinxiuchangjiang/2850-final-group/blob/main/diagram_image/class_diagram_1.png" width="700">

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

Each game runs as a self-contained HTML file loaded inside an <iframe>. The game has no knowledge of the platform internals. It communicates with the outside world through exactly two interfaces:
* **postMessage** — one-way, platform → game only. Used at game start to push player information (UIDs, seat assignments) into the iframe.
* **WebSocket** — the iframe connects directly to the backend relay endpoint. All in-game messages (moves, game state) travel through this channel without touching the platform page. When the game ends, the iframe sends OBG_GAME_OVER to the backend, which records the result and updates the room status.

This design means any new game can be added by dropping a single HTML file into static/games/ — no platform code changes required.

### 2. Security

Every incoming HTTP request passes through JwtAuthFilter before reaching any controller.

 | Component | Responsibility |
 | -- | -- |
 | JwtAuthFilter | Extracts and validates the Bearer token from each request header |
 | JwtService | Generates tokens on login; validates signature and expiry | 
 | OBGUserDetailsService | Loads user details from the database for Spring Security |

WebSocket connections are also JWT-authenticated — the token is passed as a query parameter (?token=<JWT>) and verified inside GameRelayWebSocketHandler on connection.

### 3. Controllers

Controllers handle all REST API routing. Each controller is responsible for one domain:

 | Category | Controller |
 |-- | -- |
 | Authentication | ```AuthController``` |
 | User profile | ```UserController``` |
 | Rooms | ```RoomController``` |
 | Friends | ```FriendController``` |
 | Games (public) | ```GameController, TagController``` |
 | Admin | ```AdminGameController, AdminUserController, AdminStatsController``` |

All responses follow a unified envelope: ```ApiResponse<T> { success, message, data }.```

### 4. Services
 | Service | Responsibility |
 |-- | -- |
 | ```GameRelayWebSocketHandler``` | Authenticates WebSocket connections; groups sessions by room; forwards messages between players with ```fromUid``` injected; broadcasts ```ROOM_READY``` when all seats are filled |
 | ```GameSessionService``` | Runs in its own ```@Transactional``` context; persists ```PlayHistory``` records and updates room status when a game ends |
 | ```OnlineTracker``` | In-memory presence tracker; maintains three states — ```OFFLINE, IDLE, IN_GAME```; entries expire after 90 seconds without a heartbeat |
 | ```UploadService``` | Saves uploaded files (avatars, covers, game files) to the local filesystem; resolves filename conflicts automatically |

### 5. WebSocket Relay
**Endpoint:** ```ws://host/ws/relay?roomId=<id>&token=<JWT>```

The relay is intentionally game-agnostic. It does not interpret game logic — it only routes messages between players in the same room.

**Platform → Client (broadcast)**

 | Type | Payload | Description |
 | -- | -- | -- |
 | ```PLAYER_JOINED``` | ```uid, fullName, username, players[]``` | A player connected to the room |
 | ```PLAYER_LEFT``` | ```uid``` | A player disconnected |
 | ```ROOM_READY``` | ```roomId, startTimeMs, players[]``` | All seats filled — game can start |
 | ```PONG``` | ```ts``` | Heartbeat reply |
 | ```ERROR``` | ```message``` | Connection rejected (full room, bad token) |

**Client → Platform**

 | Type | Payload | Description
 | -- | -- | --
 | ```PING``` | — | Heartbeat, not broadcast
 | ```OBG_GAME_OVER``` | ```winner: uid \| null, startTimeMs``` | Triggers result persistence and is then broadcast to all players |
 | (any other type) | any JSON | Forwarded to all room peers with ```fromUid``` injected |

### 6. Repositories
All data access uses Spring Data JPA interfaces. No raw SQL is written except for custom ```@Query``` annotations where needed (e.g. searching users by keyword, finding friendships between two users).

```UserRepository · GameRepository · GameRoomRepository · RoomPlayerRepository · FriendshipRepository · LikedGameRepository · PlayHistoryRepository · TagRepository```

### 7. Database
The project uses **H2** (embedded) during development. Because Spring Data JPA abstracts all SQL, migrating to MySQL or PostgreSQL for production only requires changing the datasource configuration in ```application.yml``` — no code changes needed.

**Tables**

 | Table | Description |
 |--|--|
 | users | Registered accounts
 | games | Game catalogue
 | tags | Game tags |
 | game_tags | Many-to-many join between games and tags |
 | game_rooms | Multiplayer rooms |
 | room_players | Players currently in a room |
 | friendships | Friend relationships and pending requests |
 | liked_games | Games liked by users 
 | play_history | Match records (WIN / LOSS / DRAW / UNKNOWN) |

### 8. Entities and DTOs

* **Entities** (mapped to database tables via JPA)

```User · Game · Tag · GameRoom · RoomPlayer · Friendship · LikedGame · PlayHistory```

* **DTOs** (used for API request/response — never expose entities directly)

```AuthResponse · UserDto · GameDto · RoomDto · RoomPlayerDto · FriendDto · FriendRequestDto · SentRequestDto```








