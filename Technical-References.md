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

![Robot fighting sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-fighting-seq.png)  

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
#### Repair items
![Robot repair item usage sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-item-repair-seq.png)
#### Movement items
![Robot movement item usage sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-item-movent-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, determines a random planet and throws events according to the result
* map service: provides a list of all planets

### Additional information

### Fighting item
The received item type determines if a robot uuid or a planet uuid is expected. E.g. robot uuid for the targeted rocket and planet uuid for the nuke.

### Repair item
The received item type determines if a robot uuid or a planet uuid is expected. E.g. robot uuid for a single repair and planet uuid for the repair swarm.

### Movement item (wormhole)
The robot service requests a list of all planets from the map service and chooses a random one. The location of the robot is changes accordingly and a success event is thrown. Additionaly, the two events after a successful movement (refer to [Robot movement sequence](./images/robot-movent-seq.png)) are also thrown.


## Mining sequence

### Sequence diagram

![Robot mining sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-mining-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, issues requests to map, processes the results and throws event according to the result  
* map service: handles the amount of available resources

### Additional information
All mining requests are received as a package from the game service and processed together. To determine if the requests are valid and the corresponding robot has the ability to mine the resource on its location, the robot service first requests the type of the resource from the map service.  
The robot service then combines all valid requests for one planet and sends a mining request with the total amount per planet to the map service. Map then returns the amount which can be mined (requested value or below) and robot then distributes the received resources fairly between all participating robots for the planet.


## Movement sequence

### Sequence diagram

![Robot movement sequence](https://github.com/The-Microservice-Dungeon/decisionlog/blob/main/_decisions/images/robot-movent-seq.png)

### Contexts which interact with this sequence

* game service: issues the command which was received by the player  
* robot service: processes the command, issues request to map, checks if two planets are neighbors, processes the results and throws event according to the result  
* map service: provides neighbors of a planet

### Additional information

A successful result of the move has to incluse all planet data of the new position. This info has to be obfuscated so that not every player can just read the most recent planet data of all visited planets. Therefore the planet info has to be obfuscated via the command uuid.  
After a successful movement two events are thrown. The first one which indicates the success of the movement. It contains the remaining energy of the robot, the planet data of the target planet and the uuids of all robots located there. The second event is mapped to the command uuid and provides all neighbors for the target planet after a successful move.  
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