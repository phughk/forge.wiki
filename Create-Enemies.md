All Enemies are stored under `res/<AdventureName>/world/enemies.json`  
  
The Json file contains an Array of Objects and each Object is one enemy.  
EnemyObject:  

```json
{                       
"name":"Golem",  
"sprite":"sprites/golem.atlas",
"deck":  "decks/waste/golem.dck",
"spawnRate":0.1,      
"life":20,                    
"speed":20, 
"rewards": []
}
```

# Fields:

## **name**
Has to be unique  
Name of the enemy, every time an other object will use an enemy, it will refer to this name.  

## **sprite**
Path to the sprite atlas for the enemy (from `res/<AdventureName>`)  
In fights against the enemy, the sprite under "Avatar" will be used as avatar picture.  
Every sprite under  
"Idle","Walk","Attack","Hit","Death"  
will be used as animation for the corresponding action.  
direction can be added to alter the animation depending on the direction like "IdleRight"  
Supported directions are "Right","Left","Up","Down","RightDown","LeftDown","LeftUp","RightUp"  
 
## **deck**
Path to the deck for the enemy (from `res/<AdventureName>`)  
If no deck is defined then the enemy will act like a treasure chest and give the rewards without a fight.  
(only for enemies in dungeons)  
The format for the deck file can be the normal forge *.dck syntax or a json file that will behave like a collection of [rewards](Create-Rewards) to get a random generated deck.  

## **life**
Base starting life total  

## **rewards**
An array of the rewards for defeating the enemy.  
see [Create Rewards](Create-Rewards) for the syntax  
