Documenting the evolving data models and capabilities of ProxStor framed by representative queries.

Note: "Bob" has userId 123

Num | Query                               | URI Example        | Data Model
----|-------------------------------------|--------------------|-----------
1   | Who does Bob know?                  | /users/123/knows   | [Data Model 1](#data-model-1)
2   | Who knows Bob?                      | /users/knows/123   | [Data Model 1](#data-model-1)
3   | What devices does Bob have?         | /users/123/devices | [Data Model 2](#data-model-2)
4   | Who has an iPhone 4?                | /users/devices     | [Data Model 2](#data-model-2)
5   | Where Bob?                          | /users/123/location|
6   | Who else is with Bob?               ||
7   | Where has Bob been?                 ||
8   | Where has Bob been in the last week?||

#### Data Model 1

[1.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.gv) / [1.png](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.png)

![Data Model 1](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)

#### Data Model 2

[2.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.gv) / [2.png](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.png)

![Data Model 2](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/2.png)