Documents
===
- [Game Architecture and Scenario](https://docs.google.com/presentation/d/1cv6uTpIELSUbj86UD6FsMT7v0SF_d_Js1QZ6khb1osY/edit#slide=id.p)
- [HackMD](https://hackmd.io/CYMwpghgrBAcwFoIAYDMAmBAWEBGWCsYwUCqAnAGxazqwgQDswlQA===)

Module Setting
===
- Character
    - Grip a mirror
    - Move continuously
    - Die(**People die if they are killed!**)
    - Reborn
- Mirror
    - Rotate
    - Be move
- Laser
    - Can be reflected by mirror
    - Can kill character
- Nexus tower
    - Can be Shoot by enemy's cannon
- Battery charger
    - Can't be moved
    - Can be charged by laser
- Cannon
    - Can Shoot enemy's tower when full charged
- Map

Game Mode
====
## Defense Tower Mode
- 遊戲畫面有
    - HUD，顯示雙方玩家目前基地的血量，持有道具及電池的充電狀態
    - 地圖及地圖物件
    - 雙方玩家角色
    - 鏡子
- 玩家可以移動鏡子(玩家和鏡子的相對位置不會改變)
- 玩家可以順時針和逆時針轉動鏡子

Class
===
- Player
- Laser
- Battery Charger
- Mirror
- Network
    - UDP
- HUD

Game Mechanism
===
## Basic Game Loop
1. Engine handle user input
2. Engine update game objects
3. Engine render game object to screen

## Client-Server Interaction
1. Client get user input and send to server
2. Server run game logic and broadcast latest game state to all client
3. Client update game state