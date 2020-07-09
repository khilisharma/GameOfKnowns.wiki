# Game of Knowns
There is no denying to the fact that millions of users around the world love playing the expeditious trivia game - Game of Knowns. This API lets users to answer a question in each round and ultimately pave the way for them to be the King of the Knowns!
## Use Cases
1. Players can create their profile.
2. Players should be able to join the game.
3. Players should be able to answer the question in each round.
   1. A player gets eliminated if the answer is wrong and the session will be closed.
   1. Players move to the next round if the answer is right. The game continues until there is a winner.
4. Players should be able to see the statistics of the game at the end of each round if they’re still playing.

## Design Considerations
### Architecture Pattern
This API is organised around REST architecture style since it offers the following advantages:
1. Platform Agnostic application : Our application should run equally well across 
all the platforms. The REST protocol separates the Client from the server and the data storage and so any changes to make the application portable on other platforms are easy to do.
2. Scalability : It is easier to distribute stateless application across load balanced servers.It is fairly easy to migrate to other servers and or make changes to the database. A stateless application is also easy to cache. 

#### Design Pattern 1
![](https://github.com/khilisharma/GameOfKnowns/blob/master/resources/Design1.jpg)

##### Pros
1. The choice of Application Load Balancer is good because we will be dealing with HTTP Requests. Also, it would ensure:
   1. High availability SLA
   1. Reduced load on web servers
   1. Immediate increase in capacity is easy to implement
   1. Fault tolerance
2. No SQL database will ensure high performance and scalability . Since this has to be a huge question bank, it needs to be relatively faster. A document based database like **MongoDB** is a highly suitable option as it is very easy to scale, no complex joins are needed and requires zero cost!
3. Flexibility to change schema structure as the business needs evolve.
4. Using a messaging queue and workers are good choices to handle changes in load.
##### Cons
1. Having a single messaging queue might create a bottleneck for incoming requests.
2. Workers might become difficult components  to maintain as the number of users increase.

#### Design Pattern 2
![](https://github.com/khilisharma/GameOfKnowns/blob/master/resources/Design2.jpg) 

##### Pros
1. The choice of Application Load Balancer is good because we will be dealing with HTTP Requests. Also, it would ensure:
   1. High availability SLA
   1. Reduced load on web servers
   1. Immediate increase in capacity is easy to implement
   1. Fault tolerance
2. A Distributed SQL database with shards can render decent performance for a less number of users.
##### Cons
1. For an increased number of users, a SQL database will give bad performance.
SQLs might become more complex and retrieval of data will be slower.
2. Increased Latency when querying because more than one shard must be searched. 

## Limitations
The game does not store the profile of players and hence, they would not be able to see any historic data.

## Supported Operations
### Join game
This operation lets the player join the next available Trivia Game. 
#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| name          | Yes           | string        | The display name of the player|

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| tokenId       | string        | Unique identifier returned to a player needed to retrieve gameId and playerId. |

### Describe Token
This can be used to retrieve the playerId, gameId and the status whether the player has been assigned to a game or not.
#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| tokenId       | Yes           | string        | Unique identifier returned to a player needed to retrieve gameId and playerId. |

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| status        | enum          | status can be either `WAIT` or `JOINED`. It shows whether the player has been assigned to a game or not. |
| playerId      | string        | UUID assigned to the player. This would be returned is the status is `JOINED`.|
| gameId        | string        | Unique identifier of the game to which the player gets joined to. This would be returned is the status is `JOINED`. |

### Get question
This can be used to display the question along with the multiple choices.

#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| playerId      | Yes           | string        | UUID assigned to the player.|
| gameId        | Yes           | string        | Unique identifier of the game to which the player gets joined to.|

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| questionId    | string        | Unique identifier for a question.  |
| questionText  | string        | Question with full text. |
| choices       | choice[]     | List of multiple choices. |

### Submit answer
This operation lets the player submit an answer for a question.

#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| playerId      | Yes           | string        | UUID assigned to the player.|
| gameId        | Yes           | string        | Unique identifier of the game to which the player gets joined to.|
| questionId    | Yes           | string        | Unique identifier for a question.|
| answerId      | Yes           | string        | Id of a choice selected from the list of multiple choices.|

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| status        | enum          | right/wrong  |

### Get statistics
This operation displays the statistics for a question/round in a game.

#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| gameId        | Yes           | string        | Unique identifier of the game to which the player gets joined to.|
| questionId    | Yes           | string        | Unique identifier for a question.|

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| playerId[]    | string        | List of playerId who submitted the right answer.  |
| playerId[]    | string        | List of playerId who submitted the wrong answer.  |




## Error Codes
1. InvalidInputException
2. IllegalArgumentException
3. InvalidRequestException
4. ResourceNotFoundException

## Database Collection
The database stores these collections:
1. games
2. questions
3. tokens

### games 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| gameId        | string        | Unique identifier of a game.  |
| round         | string        | Identifies the round in a game. |
| players       | player[]      | An Array of players who played the round in the game. |
| isBeingPlayed | boolean       | This is true when the game is ongoing. |
| questionId    | string        | Unique identifier for a question. |

#### player 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| playerId      | string        | UUID assigned to the player. |
| name          | string        | The display name of the player. |

### token
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| tokenId       | string        | Unique token for every request. |
| playerId      | string        | UUID assigned to the player. |
| gameId        | string        | Unique identifier of a game.|


#### The games Example Collection 

```
db.game.insertMany([
   {
       "gameId" : G1,
       “round” : R1,
       "players" : [
           {
               "playerId" : 1,
               "name" : “ John”
           },
           {
               "playerId" : 2,
               "name" : “Matt”
           },
           {
               "playerId" : 3,
               "name" : “Stella”
           },
           {
               "playerId" : 4,
               "name" : “Kristine”
           }
       ],
      “isBeingPlayed” : true,
      "questionId" : 1
   }
})

```
### questions 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| questionId    | string        | Unique identifier for a question. |
| answerId      | string        | Identifies the correct answer of a question.  |
| text          | string        | Text of a question. |
| choices       | choice[]      | Multiple choices to answer a question.. |

#### choice

| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| choiceId      | string        | Identifies a choice for a question’s answer. |
| text          | string        | Text of a choice. |

#### The questions Example Collection 
```
db.questions.insertMany([
   {
       "questionId" : Q1,
       “answerId” : 3,
       "text" : “Who Played the character of Jon Snow in Game of Thrones?”
       "choices" : [
           {
               "choiceId" : 1,
               "text" : “Peter Dinklage”
           },
           {
               "choiceId" : 2,
               "text" : “Isaac Hempstead”
          },
          {
               "choiceId" : 3,
               "text" : “Kit Harrington”
           }
       ]
   }
})
```
