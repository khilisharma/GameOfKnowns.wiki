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
![](https://github.com/khilisharma/GameOfKnowns/blob/master/resources/First%20design%20Consideration.png)

##### Pros
1. The choice of Application Load Balancer is good because we will be dealing with HTTP Requests. Also, it would ensure:
   1. High availability SLA
   1. Reduced load on web servers
   1. Immediate increase in capacity is easy to implement
   1. Fault tolerance
2. No SQL database will ensure high performance and scalability . Since this has to be a huge question bank, it needs to be relatively faster. A document based database like **MongoDB** is a highly suitable option as it is very easy to scale, no complex joins are needed and requires zero cost!
3. Flexibility to change schema structure as the business needs evolve.

##### Cons


#### Design Pattern 2
![](https://github.com/khilisharma/GameOfKnowns/blob/master/resources/Second%20Design%20consideration.png)

##### Pros
1. The choice of Application Load Balancer is good because we will be dealing with HTTP Requests. Also, it would ensure:
   1. High availability SLA
   1. Reduced load on web servers
   1. Immediate increase in capacity is easy to implement
   1. Fault tolerance
2. A Distributed SQL database with shards can render decent performance for a less number of users.
3. Using a messaging queue and workers are good choices to handle changes in load.
##### Cons
1. For an increased number of users, a SQL database will give bad performance.
SQLs might become more complex and retrieval of data will be slower.
2. Increased Latency when querying because more than one shard must be searched. 
3. Having a single messaging queue might create a bottleneck for incoming requests.
4. Workers might become difficult components  to maintain as the number of users increase.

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

### Is Winner
This operation displays whether the player is the winner of the game or not.

#### Request Parameters
| Parameter     | Required      | Type          | Description   |
| ------------- | ------------- | ------------- | ------------- |
| gameId        | Yes           | string        | Unique identifier of the game to which the player gets joined to.|
| playerId      | Yes           | string        | Unique identifier for a player.|

#### Response Parameters 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| isWinner      | string        | String says "IsWinner" if the player is a winner |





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
| Parameter           | Type          | Description   |
| -------------       | ------------- | ------------- |
| gameId              | string        | Unique identifier of a game.  |
| round               | string        | Identifies the round in a game. |
| players             | player[]      | An Array of players who played the round in the game. |
| createdAt           | timestamp     | The time at which the game was created. |
| questionId          | string        | Unique identifier for a question. |
| firstChoiceCount    | number        | Keeps the count of players who submitted first choice as their answer.|
| secondChoiceCount   | number        | Keeps the count of players who submitted second choice as their answer. |
| thirdChoiceCount    | number        | Keeps the count of players who submitted third choice as their answer. |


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
| playerName    | string        | Name of the player.|


#### The games Example Collection 

```
{ "_id" : ObjectId("5f100156978f8c8fe7172e02"), "createdAt" : "1594884219", "firstChoiceCount" : 1, "gameId" : "G85c6c63e-6dbe-41df-bf66-78f71bdea928", "gameStatus" : "CLOSED", "players" : [ { "playerId" : "ee0bc05e-f3f6-4457-b39a-ffcd69ab76eb" } ], "questionId" : "92999544118897", "round" : "2", "secondChoiceCount" : 0, "thirdChoiceCount" : 0 }
```
### questions 
| Parameter     | Type          | Description   |
| ------------- | ------------- | ------------- |
| questionId    | string        | Unique identifier for a question. |
| rightAnswer   | object        | Key value pair which stores id and text. |
| questionText  | string        | Text of a question. |
| choices       | object        | Key-value pairs of individual choice.|


#### The questions Example Collection 
```
try{ db.questions.insertMany(
  [
  {
    "questionId": "32562217468692",
    "questionText": "Which of the following is not the name of a &quot;Bond Girl&quot;? ",
    "rightAnswer": {
      "id": "1",
      "text": "Vanessa Kensington"
    },
    "choices": {
      "1": "1",
      "2": "Mary Goodnight",
      "3": "Pam Bouvier"
    }
  },
  {
    "questionId": "759813378857",
    "questionText": "Who created the digital distribution platform Steam?",
    "rightAnswer": {
      "id": "3",
      "text": "Valve"
    },
    "choices": {
      "1": "Ubisoft",
      "2": "Pixeltail Games",
      "3": "3"
    }
  }
]
); } catch(e){ print(e); };

```

#### The tokens Example Collection 
```
"_id" : ObjectId("5f0fef72978f8c8fe71717ff"), "gameId" : "Gab682157-4d18-48c6-9361-e78331bfaf38", "playerId" : "9f0b0aac-bbca-4193-9009-9f4704b94eb4", "playerName" : "Jordan", "tokenId" : "bd35b167-0636-44f7-b369-af8297a8354f"
```
