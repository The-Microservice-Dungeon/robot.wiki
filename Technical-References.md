# Domain model

![Domainmodel Robot v1](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/Domainmodel_Robot_v1.jpg)

- movement: robot doesn't need the whole map, it just asks the map service if the received movement command is valid; robot also needs the feedback from the map which movement-difficulty the commanded move has
- upgrade status: robot receives the data from trading if upgrades are bought, stores this and tracks the multiplier (which is dependant on the total bought upgrades for each robot)
- inventory - resources: simple counter for each resource type which can be added/subtracted
- robot: health, attack power, energy, position (+ tiletype(spawn, spacestation, normal)), ownership of player, upgrade status, inventory (capacity, contents), special item holding

# Sequence diagrams

## Blocking sequence

### Sequence diagram

![Robot blocking sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-block-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command and throws event according to the result

### Additional information

No other service needs to know whether a planet is blocked or not so this information is managed within the robot context exclusively.


## Fighting Sequence

### Sequence diagram

![Robot fighting sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-item-fighting-seq.png)  

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command and throws event according to the result

### Additional information

The event which is thrown as a result of the fighting sequence is puplic available information, as long as someone knows the robot uuid he can listen and use the gathered information.  
Hiding the result behind a command uuid will obfuscate the information but results in problems for getting the needed information to the owner of the attacked robot (he doesn't know the command uuid and never will at the current draft of the command structure)


## Item usage sequence

### Sequence diagram

#### Fighting items
![Robot combat item usage sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-item-fighting-seq.png)
#### Movement items
![Robot movement item usage sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-item-movent-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, requests random planet from map and throws event according to the result
* map service: provides a random existing planet

### Additional information

#### Fighting item
The received item type determines if a robot uuid or a planet uuid is expected.

#### Movement item (wormhole)
The robot service needs the possibility to ask the map for a random valid planet uuid, get all planet data (analog to regular movement) and then throw the result as event with command uuid (to obfuscate) and planet info. This is very close to the movement but doesn't happen with the batch of regular movement commands. 

### Problem with movement item (wormhole)

After a successful move the player gets the new planet data obfuscated while not sending the planet uuid. Therefore the player can map the info with the help of the command uuid he got (he knows the planet uuid he sent his robot to so he can easily map). BUT: If movement happens with a randomized target planet the same method to obfuscate the planet info of the new planet doesn't work anymore because the event then has to contain the planet uuid to tell the player where this robot is. The solution would be to never tell the player which uuid a planet has, just giving him the info that there are neighbors "norht, east, south, west" and handling movement with that. (While considering this, don't forget about the validation done by the trading service whether a given planet uuid is a spacestation to check if trading in general is allowed - and other uses of the planet uuid)


## Mining sequence

### Sequence diagram

![Robot mining sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-mining-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, issues requests to map, processes the results and throws event according to the result  
* map service: handles the amount of available resources

### Additional information

All mining requests issued to the map service have to be processed by them before sending the results back to the robot service.    
The player states which resource should be mined, so the robot service just checks if the specific robot is able to do that (mining level) and if yes, calculates the amount. The robot service then combines all requests for one planet and sends a mining request with the total amount per planet to the map service. Map then returns the amount which can be mined (requested value or below) and robot then distributes the received resources fairly between all participating robots for the planet.


## Movement sequence

### Sequence diagram

![Robot movement sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-movent-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, issues requests to map, processes the results and throws event according to the result  
* map service: checks the validation of the move by providing info whether 2 planets are neighbors or not

### Additional information

A successful result of the move has to incluse all planet data of the new position. This info has to be obfuscated so that not every player can just read the most recent planet data of all visited planets. Therefore the planet info has to be obfuscated via the command uuid. The map doesn't know this uuid which means that robot has to forward the planet info.
If a player tries to move a robot which is on a blocked planet, the robot service will just throw an event to report the failure and that round is lost for that specific robot.


## Regeneration sequence

### Sequence diagram

![Robot regeneration sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-regenerate-seq.png)

### Contexts which interact with this sequence

game service: issues the command which was received by the player  
robot service: processes the command and throws event according to the result

### Additional information

Special case "regenerate twice the amount of energy on own spawn point" is probably out of scope because the robot service does not know the initial spawn location of the player - maybe there isn't one at all (game init: player has to buy his first robot and therefore has no designated personal spawn)

## Upgrade sequence

### Sequence diagram

![Robot upgrade sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-upgrade-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player to the trading service  
* trading service: processes the command, checks if position is a spacestation, checks if player has enough money, sends request to robot, receives answer from robot, adjusts wallet of player and throws success or failure event  
* robot service: validate robot position and do the upgrade (answer is success or failure)

### Additional information

The trading service has to handle the communication with the game service and has to throw the events which report the results.  
The robot service only has to validate the position of the given robot and check if the bought upgrade is possible. If yes: do the upgrade and answer with success to the trading service and if no, answers with report of failure. The rest is handled by the trading service.