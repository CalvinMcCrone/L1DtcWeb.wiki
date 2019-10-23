Variables  

 playerXpos, playerYpos, const PLAYERSIZE, playerspeed

 lifecount, POINTS 
 MaxDspeed, difficultySpeed
 oneClick 
         
 gameStarting, singleloading, gamestop

 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemys, totalEnemies, enemyCount, enemies, enemyXpos, enemyYpos, ENEMY_SIZE, enemyXspeed, enemyYspeed 

 

Events 

 upKeyPressed, downKeyPressed, leftKeyPressed, rightKeyPressed 
 const UP_KEY, const DOWN_KEY, const LEFT_KEY, const RIGHT_KEY 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

 

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  