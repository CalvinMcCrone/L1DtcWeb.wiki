Variables  

 playerXpos, playerYpos, const PLAYERSIZE, playerspeed

 lifecount, POINTS 
 MaxDspeed, difficultySpeed
 oneClick 
         
 gameStarting, singleloading, gamestop

 

Array  

enemyXpos, enemyYpos, ENEMY_SIZE, enemyXspeed, enemies, totalenemies, enemycount 

 

Object  

enemys, totalEnemies, enemyCount, enemies, enemyXpos, enemyYpos, ENEMY_SIZE, enemyXspeed, enemyYspeed 

 

Events 

 upKeyPressed, downKeyPressed, leftKeyPressed, rightKeyPressed 
 const UP_KEY, const DOWN_KEY, const LEFT_KEY, const RIGHT_KEY 

 

Functions  

Mainloop // runs 60times per second basic runs game 

gamestop == false then run all functions inside it else display endgame score and username 



 

playerMove 

if upKeyPressed == true & oneClick == true then playerYpos -= playerspeed and oneClick = false
if downKeyPressed == true & oneClick == true then playerYpos += playerspeed and oneClick = false           
if rightKeyPressed == true & oneClick == true then playerXpos += playerspeed and oneClick = false;
if leftKeyPressed == true & oneClick == true then playerXpos -= playerspeed and oneClick = false;



 


 

 



 

 

  