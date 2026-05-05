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

