Documenting the evolving capabilities of ProxStor framed by representative queries.

Note: "Bob" is userId 123

Num | Query                               | URI Example        | Data Model
----|-------------------------------------|--------------------|-----------
1   | Who does Bob know?                  | /users/123/knows   | [Link to Header](#header)
1   | Who does Bob know?                  | /users/123/knows   | [1.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.gv) / ![Data Model 2](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)
2   | Who knows Bob?                      | /users/knows/123   | [1.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.gv) / [1.png](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)
3   | What devices does Bob have?         | /users/123/devices |[2.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.gv) / [2.png](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/2.png)
4   | Who has an iPhone 4?                | /users/devices     | [2.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/2.gv) / [2.png](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/2.png)

### Data Model 1

[1.gv](https://github.com/jgiannoules/proxstor/blob/master/data_model/1.gv) / [1.png](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)

![Data Model 2](https://raw.githubusercontent.com/jgiannoules/proxstor/master/data_model/1.png)