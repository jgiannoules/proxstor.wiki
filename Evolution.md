Documenting the evolving data models and capabilities of ProxStor framed by representative queries.

Notes:
* "Bob" has imaginary userId 123
* "the Arcade" has locId of 456

Num | Query                               | URI Example          | Data Model
----|-------------------------------------|----------------------|-----------
1   | Who does Bob know?                  | /users/123/knows     | [Data Model 1](#data-model-1)
2   | Who knows Bob?                      | /users/knows/123     | [Data Model 1](#data-model-1)
3   | What devices does Bob have?         | /users/123/devices   | [Data Model 2](#data-model-2)
4   | Who has an iPhone 4?                | /users/devices       | [Data Model 2](#data-model-2)
5   | List all Sensors in the Arcade      | /locations/456/      |
6   | Bob enters Arcade                   | /user/123/sensor/789/entry |
7   | Bob exits Arcade                    | /user/123/sensor/789/exit |
x   | Where is Bob?                       | /users/123/location  |
x   | Who else is with Bob?               | /users/location/987  |
x   | What is Bob's location history?     | /users/123/location/from/xx
x   | Where has Bob been in the last week?| /users/123/location/from/xx/to/yy |

#### Data Model 1

[1.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.gv) / [1.png](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.png)

![Data Model 1](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)

#### Data Model 2

[2.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.gv) / [2.png](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.png)

![Data Model 2](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/2.png)

#### Data Model 3

<TBD>